<script lang="ts">
	import { onDestroy } from "svelte";
	import Icon from "@iconify/svelte";
	import {
		agregarProducto,
		actualizarCategoria,
		actualizarProducto,
		eliminarCategoria,
		eliminarProducto,
		categoriasDeProducto,
		escucharCategorias,
		escucharProductos,
		guardarCategoria,
		subirImagenCategoria,
		subirImagenProducto,
		renombrarCategoria,
		type Categoria,
		type Producto,
		type Tono
	} from "$lib/inventario";
	import { leerPrecioUSD } from "$lib/utils/moneda";

	let productos = $state<Producto[]>([]);
	let categorias = $state<Categoria[]>([]);
	let busquedaProducto = $state("");
	let cargando = $state(true);
	let error = $state<string | null>(null);
	let guardando = $state(false);
	let subiendoImagen = $state(false);
	let guardandoCategoria = $state(false);
	let subiendoImagenCategoria = $state(false);

	const formularioVacio = {
		Nombre: "",
		categorias: [] as string[],
		marca: "",
		descripcion: "",
		especificacion: "",
		ingredientes: "",
		modoDeUso: "",
		// Texto: se acepta "30,5" o "30.50" (ver leerPrecioUSD).
		precio: "",
		precioAnterior: "",
		stock: 0,
		popular: false,
		nuevoIngreso: false
	};

	let formulario = $state({ ...formularioVacio });
	let archivoImagen = $state<File | null>(null);
	let vistaPreviaImagen = $state<string | null>(null);
	let inputImagen = $state<HTMLInputElement | null>(null);

	const formularioCategoriaVacio = {
		nombre: "",
		descripcion: "",
		imagen: ""
	};

	let formularioCategoria = $state({ ...formularioCategoriaVacio });
	let archivoImagenCategoria = $state<File | null>(null);
	let vistaPreviaImagenCategoria = $state<string | null>(null);
	let inputImagenCategoria = $state<HTMLInputElement | null>(null);
	let categoriaEditandoId = $state<string | null>(null);
	/** Nombre con el que se abrió la edición, para detectar el renombrado. */
	let nombreCategoriaOriginal = $state("");
	let avisoCategoria = $state("");

	function manejarSeleccionImagen(evento: Event) {
		const archivo = (evento.target as HTMLInputElement).files?.[0] ?? null;

		if (vistaPreviaImagen) {
			URL.revokeObjectURL(vistaPreviaImagen);
		}

		archivoImagen = archivo;
		vistaPreviaImagen = archivo ? URL.createObjectURL(archivo) : null;
	}

	function limpiarImagenSeleccionada() {
		if (vistaPreviaImagen) {
			URL.revokeObjectURL(vistaPreviaImagen);
		}

		archivoImagen = null;
		vistaPreviaImagen = null;

		if (inputImagen) {
			inputImagen.value = "";
		}
	}

	function manejarSeleccionImagenCategoria(evento: Event) {
		const archivo = (evento.target as HTMLInputElement).files?.[0] ?? null;

		if (vistaPreviaImagenCategoria) {
			URL.revokeObjectURL(vistaPreviaImagenCategoria);
		}

		archivoImagenCategoria = archivo;
		vistaPreviaImagenCategoria = archivo ? URL.createObjectURL(archivo) : null;
	}

	function limpiarImagenSeleccionadaCategoria() {
		if (vistaPreviaImagenCategoria) {
			URL.revokeObjectURL(vistaPreviaImagenCategoria);
		}

		archivoImagenCategoria = null;
		vistaPreviaImagenCategoria = null;
		formularioCategoria.imagen = "";

		if (inputImagenCategoria) {
			inputImagenCategoria.value = "";
		}
	}

	function prepararEdicionCategoria(categoria: Categoria) {
		categoriaEditandoId = categoria.id;
		nombreCategoriaOriginal = categoria.nombre;
		formularioCategoria = {
			nombre: categoria.nombre,
			descripcion: categoria.descripcion,
			imagen: categoria.imagen
		};
		vistaPreviaImagenCategoria = categoria.imagen || null;
		archivoImagenCategoria = null;
	}

	function resetearFormularioCategoria() {
		categoriaEditandoId = null;
		formularioCategoria = { ...formularioCategoriaVacio };
		archivoImagenCategoria = null;
		if (vistaPreviaImagenCategoria) {
			URL.revokeObjectURL(vistaPreviaImagenCategoria);
		}
		vistaPreviaImagenCategoria = null;
		if (inputImagenCategoria) {
			inputImagenCategoria.value = "";
		}
	}

	type CambiosProducto = {
		Tipo?: string;
		categorias?: string[];
		marca?: string;
		descripcion?: string;
		ingredientes?: string;
		modoDeUso?: string;
		precio?: number;
		precioAnterior?: number;
		stock?: number;
		popular?: boolean;
		nuevoIngreso?: boolean;
	};
	const cambiosPorGuardar = $state<Record<string, CambiosProducto>>({});
	// Productos cuyo precio en la tabla está mal escrito (no se guardan).
	const preciosInvalidos = $state<Record<string, boolean>>({});

	/**
	 * Precio escrito en la tabla. Mientras el texto no es un precio válido
	 * (por ejemplo "30," a medio escribir) no se toca lo que se escribe ni
	 * se guarda un 0: solo se marca el campo.
	 */
	function cambiarPrecioEnTabla(id: string, texto: string) {
		const precio = leerPrecioUSD(texto);
		if (precio === null) {
			preciosInvalidos[id] = true;
			return;
		}
		delete preciosInvalidos[id];
		actualizarCampoPendiente(id, "precio", precio);
	}

	const preciosAnterioresInvalidos = $state<Record<string, boolean>>({});

	function cambiarPrecioAnteriorEnTabla(id: string, texto: string) {
		if (texto.trim() === "" || texto.trim() === "0") {
			delete preciosAnterioresInvalidos[id];
			actualizarCampoPendiente(id, "precioAnterior", 0);
			return;
		}
		const precio = leerPrecioUSD(texto);
		if (precio === null) {
			preciosAnterioresInvalidos[id] = true;
			return;
		}
		delete preciosAnterioresInvalidos[id];
		actualizarCampoPendiente(id, "precioAnterior", precio);
	}

	/* ---- Ofertas globales ---- */

	let ofertaDescuento = $state("");
	let ofertaCategoria = $state("todas");
	let ofertaProductosSeleccionados = $state<Set<string>>(new Set());
	let busquedaOferta = $state("");
	let aplicandoOferta = $state(false);
	let quitandoOferta = $state(false);
	let avisoOferta = $state("");

	const productosFiltradosOferta = $derived.by(() => {
		const texto = busquedaOferta.trim().toLowerCase();
		if (!texto) return productos;
		return productos.filter(
			(p) =>
				p.Nombre.toLowerCase().includes(texto) ||
				p.marca.toLowerCase().includes(texto)
		);
	});

	function alternarProductoOferta(id: string, marcado: boolean) {
		const nuevo = new Set(ofertaProductosSeleccionados);
		if (marcado) nuevo.add(id);
		else nuevo.delete(id);
		ofertaProductosSeleccionados = nuevo;
	}

	function seleccionarTodosOferta() {
		ofertaProductosSeleccionados = new Set(productosFiltradosOferta.map((p) => p.id));
	}

	function deseleccionarTodosOferta() {
		ofertaProductosSeleccionados = new Set();
	}

	function obtenerObjetivoOferta(): Producto[] {
		if (ofertaCategoria === "productos-especificos") {
			return productos.filter((p) => ofertaProductosSeleccionados.has(p.id));
		}
		if (ofertaCategoria === "todas") return productos;
		return productos.filter(
			(p) => p.categorias?.includes(ofertaCategoria) || p.Tipo === ofertaCategoria
		);
	}

	async function aplicarOfertaGlobal() {
		const pct = leerPrecioUSD(ofertaDescuento);
		if (pct === null || pct <= 0 || pct >= 100) {
			error = "Escribe un descuento válido (ej: 20 para 20%).";
			return;
		}

		const objetivo = obtenerObjetivoOferta();
		if (ofertaCategoria === "productos-especificos" && objetivo.length === 0) {
			error = "Selecciona al menos un producto.";
			return;
		}

		if (objetivo.length === 0) {
			error = ofertaCategoria === "todas"
				? "No hay productos en el inventario."
				: "No hay productos en la categoría seleccionada.";
			return;
		}

		const confirmado = confirm(
			`¿Aplicar ${pct}% de descuento a ${objetivo.length} producto${objetivo.length === 1 ? "" : "s"}?\n\nEl precio actual quedará como precio anterior (tachado) y el nuevo precio será el precio con descuento.`
		);
		if (!confirmado) return;

		aplicandoOferta = true;
		error = null;

		try {
			for (const p of objetivo) {
				const precioConDescuento = Math.round(p.precio * (1 - pct / 100) * 100) / 100;
				await actualizarProducto(p.id, {
					precioAnterior: p.precioAnterior > 0 ? p.precioAnterior : p.precio,
					precio: precioConDescuento
				});
			}
			avisoOferta = `Oferta del ${pct}% aplicada a ${objetivo.length} producto${objetivo.length === 1 ? "" : "s"}.`;
			setTimeout(() => { avisoOferta = ""; }, 5000);
		} catch (err) {
			error = err instanceof Error ? err.message : "No se pudo aplicar la oferta.";
		} finally {
			aplicandoOferta = false;
		}
	}

	async function quitarOfertaGlobal() {
		const base = obtenerObjetivoOferta();
		const objetivo = base.filter(
			(p) => p.precioAnterior > 0 && p.precioAnterior > p.precio
		);
		if (ofertaCategoria === "productos-especificos" && base.length === 0) {
			error = "Selecciona al menos un producto.";
			return;
		}

		if (objetivo.length === 0) {
			avisoOferta = "No hay productos en oferta en la selección actual.";
			setTimeout(() => { avisoOferta = ""; }, 3000);
			return;
		}

		const confirmado = confirm(
			`¿Quitar la oferta de ${objetivo.length} producto${objetivo.length === 1 ? "" : "s"}?\n\nSe restaurará el precio original.`
		);
		if (!confirmado) return;

		quitandoOferta = true;
		error = null;

		try {
			for (const p of objetivo) {
				await actualizarProducto(p.id, {
					precio: p.precioAnterior,
					precioAnterior: 0
				});
			}
			avisoOferta = `Oferta quitada de ${objetivo.length} producto${objetivo.length === 1 ? "" : "s"}.`;
			setTimeout(() => { avisoOferta = ""; }, 5000);
		} catch (err) {
			error = err instanceof Error ? err.message : "No se pudo quitar la oferta.";
		} finally {
			quitandoOferta = false;
		}
	}

	const nombresCategorias = $derived(
		categorias
			.map((categoria) => categoria.nombre)
			.filter((nombre) => nombre.trim().length > 0)
	);

	const productosFiltrados = $derived.by(() => {
		const texto = busquedaProducto.trim().toLowerCase();
		if (!texto) return productos;

		return productos.filter((producto) => {
			return (
				producto.Nombre.toLowerCase().includes(texto) ||
				producto.marca.toLowerCase().includes(texto) ||
				categoriasDeProducto(producto).some((categoria) =>
					categoria.toLowerCase().includes(texto)
				)
			);
		});
	});

	function opcionesTipo(tipoActual?: string) {
		const opciones = [...nombresCategorias];
		if (tipoActual && !opciones.includes(tipoActual)) {
			opciones.push(tipoActual);
		}
		return opciones;
	}

	/* ---------------- Fotos adicionales y tonos ---------------- */

	let productoEditandoMedios = $state<Producto | null>(null);
	let imagenPrincipalEdicion = $state("");
	let galeriaEdicion = $state<string[]>([]);
	let tonosEdicion = $state<Tono[]>([]);
	let subiendoMedios = $state(false);
	let guardandoMedios = $state(false);
	let progresoMedios = $state("");
	let inputGaleria = $state<HTMLInputElement | null>(null);
	let inputTono = $state<HTMLInputElement | null>(null);
	let inputPrincipal = $state<HTMLInputElement | null>(null);

	function abrirMedios(producto: Producto) {
		productoEditandoMedios = producto;
		imagenPrincipalEdicion = producto.imagen;
		galeriaEdicion = [...producto.imagenes];
		tonosEdicion = producto.tonos.map((tono) => ({ ...tono }));
		progresoMedios = "";
		error = null;
	}

	function cerrarMedios() {
		productoEditandoMedios = null;
		imagenPrincipalEdicion = "";
		galeriaEdicion = [];
		tonosEdicion = [];
		if (inputGaleria) inputGaleria.value = "";
		if (inputTono) inputTono.value = "";
		if (inputPrincipal) inputPrincipal.value = "";
	}

	async function cambiarImagenPrincipal(evento: Event) {
		const archivo = (evento.target as HTMLInputElement).files?.[0];
		if (!archivo) return;

		subiendoMedios = true;
		error = null;

		try {
			progresoMedios = "Subiendo la foto principal...";
			imagenPrincipalEdicion = await subirImagenProducto(archivo);
		} catch (err) {
			error =
				err instanceof Error
					? err.message
					: "No se pudo subir la foto principal.";
		} finally {
			subiendoMedios = false;
			progresoMedios = "";
			if (inputPrincipal) inputPrincipal.value = "";
		}
	}

	async function subirAGaleria(evento: Event) {
		const archivos = Array.from(
			(evento.target as HTMLInputElement).files ?? []
		);
		if (archivos.length === 0) return;

		subiendoMedios = true;
		error = null;

		try {
			for (const [indice, archivo] of archivos.entries()) {
				progresoMedios = `Subiendo ${indice + 1} de ${archivos.length}...`;
				galeriaEdicion = [
					...galeriaEdicion,
					await subirImagenProducto(archivo)
				];
			}
		} catch (err) {
			error =
				err instanceof Error ? err.message : "No se pudo subir la foto.";
		} finally {
			subiendoMedios = false;
			progresoMedios = "";
			if (inputGaleria) inputGaleria.value = "";
		}
	}

	async function subirTono(evento: Event) {
		const archivo = (evento.target as HTMLInputElement).files?.[0];
		if (!archivo) return;

		subiendoMedios = true;
		error = null;

		try {
			progresoMedios = "Subiendo la foto del tono...";
			const url = await subirImagenProducto(archivo);
			tonosEdicion = [
				...tonosEdicion,
				{ nombre: `Tono ${tonosEdicion.length + 1}`, color: "", imagen: url }
			];
		} catch (err) {
			error =
				err instanceof Error ? err.message : "No se pudo subir el tono.";
		} finally {
			subiendoMedios = false;
			progresoMedios = "";
			if (inputTono) inputTono.value = "";
		}
	}

	function quitarDeGaleria(url: string) {
		galeriaEdicion = galeriaEdicion.filter((imagen) => imagen !== url);
	}

	function quitarTono(indice: number) {
		tonosEdicion = tonosEdicion.filter((_, i) => i !== indice);
	}

	async function guardarMedios() {
		const producto = productoEditandoMedios;
		if (!producto) return;

		guardandoMedios = true;
		error = null;

		try {
			await actualizarProducto(producto.id, {
				imagen: imagenPrincipalEdicion || producto.imagen,
				imagenes: [...galeriaEdicion],
				// Un tono sin nombre confundiría al comprador, así que se
				// le pone uno por defecto antes de guardar.
				tonos: tonosEdicion.map((tono, indice) => ({
					nombre: tono.nombre.trim() || `Tono ${indice + 1}`,
					color: tono.color.trim(),
					imagen: tono.imagen
				}))
			});

			cerrarMedios();
		} catch (err) {
			error =
				err instanceof Error
					? err.message
					: "No se pudieron guardar las fotos.";
		} finally {
			guardandoMedios = false;
		}
	}

	/** Categorías de un producto, contando las pendientes de guardar. */
	function categoriasDe(producto: Producto): string[] {
		return (
			cambiosPorGuardar[producto.id]?.categorias ??
			categoriasDeProducto(producto)
		);
	}

	function alternarCategoriaFormulario(nombre: string, marcado: boolean) {
		formulario.categorias = marcado
			? [...formulario.categorias, nombre]
			: formulario.categorias.filter((categoria) => categoria !== nombre);
	}

	/**
	 * Marca o desmarca una categoría de un producto ya existente. "Tipo"
	 * se mantiene apuntando a la primera categoría para que los pedidos
	 * viejos y la búsqueda sigan funcionando igual.
	 */
	function alternarCategoriaProducto(
		producto: Producto,
		nombre: string,
		marcado: boolean
	) {
		const actuales = categoriasDe(producto);

		const nuevas = marcado
			? [...actuales, nombre]
			: actuales.filter((categoria) => categoria !== nombre);

		if (nuevas.length === 0) {
			error = "Cada producto debe quedar en al menos una categoría.";
			return;
		}

		error = null;
		actualizarCampoPendiente(producto.id, "categorias", nuevas);
		actualizarCampoPendiente(producto.id, "Tipo", nuevas[0]);
	}

	const detenerProductos = escucharProductos(
		(datos) => {
			productos = datos;
			cargando = false;
		},
		(err) => {
			error = err.message;
			cargando = false;
		}
	);

	const detenerCategorias = escucharCategorias(
		(datos) => {
			categorias = datos;
		},
		(err) => {
			error = err.message;
		}
	);

	onDestroy(() => {
		detenerProductos();
		detenerCategorias();
		if (vistaPreviaImagen) {
			URL.revokeObjectURL(vistaPreviaImagen);
		}
		if (vistaPreviaImagenCategoria) {
			URL.revokeObjectURL(vistaPreviaImagenCategoria);
		}
	});

	async function manejarAgregar(evento: SubmitEvent) {
		evento.preventDefault();

		if (!formulario.Nombre.trim() || formulario.categorias.length === 0) {
			error = "El nombre y al menos una categoría son obligatorios.";
			return;
		}

		if (!archivoImagen) {
			error = "Selecciona una imagen para el producto.";
			return;
		}

		const precio = leerPrecioUSD(formulario.precio);
		if (precio === null) {
			error = "Escribe un precio válido, por ejemplo 30 o 30,50.";
			return;
		}

		const precioAnteriorForm = formulario.precioAnterior.trim()
			? leerPrecioUSD(formulario.precioAnterior)
			: 0;
		if (precioAnteriorForm === null) {
			error = "El precio anterior no es válido. Déjalo vacío si no hay oferta.";
			return;
		}

		guardando = true;
		error = null;

		try {
			subiendoImagen = true;
			const urlImagen = await subirImagenProducto(archivoImagen);
			subiendoImagen = false;

			await agregarProducto({
				Nombre: formulario.Nombre.trim(),
				// "Tipo" es la categoría principal y se mantiene en sincronía
				// con la primera de la lista, por compatibilidad.
				Tipo: formulario.categorias[0],
				categorias: [...formulario.categorias],
				marca: formulario.marca.trim(),
				descripcion: formulario.descripcion.trim(),
				especificacion: formulario.especificacion.trim(),
				ingredientes: formulario.ingredientes.trim(),
				modoDeUso: formulario.modoDeUso.trim(),
				imagen: urlImagen,
				// Las fotos adicionales y los tonos se agregan después,
				// desde el botón "Fotos y tonos" de cada producto.
				imagenes: [],
				tonos: [],
				precio,
				precioAnterior: precioAnteriorForm,
				stock: Number(formulario.stock) || 0,
				popular: formulario.popular,
				nuevoIngreso: formulario.nuevoIngreso
			});

			formulario = { ...formularioVacio };
			limpiarImagenSeleccionada();
		} catch (err) {
			error =
				err instanceof Error
					? err.message
					: "No se pudo agregar el producto.";
		} finally {
			subiendoImagen = false;
			guardando = false;
		}
	}

	async function manejarEliminar(id: string, nombre: string, imagen: string) {
		const confirmado = confirm(`¿Eliminar "${nombre}" del inventario?`);
		if (!confirmado) return;

		try {
			await eliminarProducto(id, imagen);
		} catch (err) {
			error =
				err instanceof Error
					? err.message
					: "No se pudo eliminar el producto.";
		}
	}

	async function manejarEliminarCategoria(categoria: Categoria) {
		const confirmado = confirm(
			`¿Eliminar la categoría "${categoria.nombre}"? Los productos que la usan no se eliminarán, pero perderán esta descripción e imagen personalizada.`,
		);
		if (!confirmado) return;

		try {
			await eliminarCategoria(categoria.id, categoria.imagen);

			if (categoriaEditandoId === categoria.id) {
				resetearFormularioCategoria();
			}
		} catch (err) {
			error =
				err instanceof Error
					? err.message
					: "No se pudo eliminar la categoría.";
		}
	}

	function actualizarCampoPendiente<K extends keyof CambiosProducto>(
		id: string,
		campo: K,
		valor: CambiosProducto[K]
	) {
		cambiosPorGuardar[id] = {
			...cambiosPorGuardar[id],
			[campo]: valor
		};
	}

	async function manejarGuardarProducto(id: string) {
		const cambios = cambiosPorGuardar[id];
		if (preciosInvalidos[id]) {
			error = "El precio no es válido: escríbelo como 30 o 30,50.";
			return;
		}
		if (preciosAnterioresInvalidos[id]) {
			error = "El precio anterior no es válido. Escríbelo como 35 o 35,50, o ponlo en 0 para quitar la oferta.";
			return;
		}
		if (!cambios || Object.keys(cambios).length === 0) return;

		try {
			await actualizarProducto(id, cambios);
			delete cambiosPorGuardar[id];
		} catch (err) {
			error =
				err instanceof Error
					? err.message
					: "No se pudo actualizar el producto.";
		}
	}

	async function manejarGuardarCategoria(evento: SubmitEvent) {
		evento.preventDefault();

		if (!formularioCategoria.nombre.trim()) {
			error = "El nombre de la categoría es obligatorio.";
			return;
		}

		guardandoCategoria = true;
		error = null;

		try {
			let imagenFinal = formularioCategoria.imagen;

			if (archivoImagenCategoria) {
				subiendoImagenCategoria = true;
				imagenFinal = await subirImagenCategoria(archivoImagenCategoria);
				subiendoImagenCategoria = false;
			}

			if (categoriaEditandoId) {
				const nombreNuevo = formularioCategoria.nombre.trim();

				// Si le cambiaron el nombre, hay que actualizar también
				// todos los productos que la usaban: guardan la categoría
				// por su nombre, no por su id.
				if (nombreNuevo !== nombreCategoriaOriginal) {
					const migrados = await renombrarCategoria(
						categoriaEditandoId,
						nombreCategoriaOriginal,
						nombreNuevo
					);

					avisoCategoria =
						migrados > 0
							? `Categoría renombrada. Se actualizaron ${migrados} producto${migrados === 1 ? "" : "s"}.`
							: "Categoría renombrada.";

					setTimeout(() => {
						avisoCategoria = "";
					}, 5000);
				}

				await actualizarCategoria(categoriaEditandoId, {
					nombre: nombreNuevo,
					descripcion: formularioCategoria.descripcion.trim(),
					imagen: imagenFinal
				});
			} else {
				await guardarCategoria({
					nombre: formularioCategoria.nombre.trim(),
					descripcion: formularioCategoria.descripcion.trim(),
					imagen: imagenFinal
				});
			}

			resetearFormularioCategoria();
		} catch (err) {
			error =
				err instanceof Error
					? err.message
					: "No se pudo guardar la categoría.";
		} finally {
			subiendoImagenCategoria = false;
			guardandoCategoria = false;
		}
	}
</script>

<section class="mx-auto max-w-6xl px-6 py-12">
	<p class="font-Manrope text-3xl text-slate-700">Inventario</p>

	{#if error}
		<div class="mt-4 rounded-xl bg-red-50 px-4 py-3 text-sm text-red-700">
			{error}
		</div>
	{/if}

	<!-- ===== SECCIÓN OFERTAS ===== -->
	<div class="mt-8 rounded-2xl border border-rose-100 bg-rose-50 p-6">
		<div class="mb-4 flex items-center gap-3">
			<span class="rounded-full bg-rose-500 px-3 py-1 text-xs font-bold uppercase tracking-widest text-white">
				Ofertas
			</span>
			<p class="font-Manrope text-xl text-slate-700">Gestión de ofertas</p>
		</div>

		{#if avisoOferta}
			<div class="mb-4 rounded-xl bg-green-50 px-4 py-3 text-sm text-green-700">
				{avisoOferta}
			</div>
		{/if}

		<div class="grid gap-4 sm:grid-cols-3">
			<div class="flex flex-col gap-1">
				<label for="oferta-descuento" class="text-sm font-semibold text-slate-600">
					Descuento (%)
				</label>
				<input
					id="oferta-descuento"
					type="text"
					inputmode="decimal"
					placeholder="Ej: 20 (para 20% off)"
					bind:value={ofertaDescuento}
					class="rounded-lg border border-slate-200 bg-white px-3 py-2 text-sm"
				/>
			</div>

			<div class="flex flex-col gap-1">
				<label for="oferta-categoria" class="text-sm font-semibold text-slate-600">
					Aplicar a
				</label>
				<select
					id="oferta-categoria"
					bind:value={ofertaCategoria}
					class="rounded-lg border border-slate-200 bg-white px-3 py-2 text-sm text-slate-700"
				>
					<option value="todas">Todos los productos</option>
					{#each nombresCategorias as nombre}
						<option value={nombre}>{nombre}</option>
					{/each}
					<option value="productos-especificos">Productos específicos...</option>
				</select>
			</div>

			<div class="flex items-end gap-2">
				<button
					type="button"
					onclick={aplicarOfertaGlobal}
					disabled={aplicandoOferta || quitandoOferta}
					class="flex-1 rounded-full bg-rose-500 px-4 py-2.5 text-sm font-semibold text-white transition hover:bg-rose-600 disabled:opacity-50"
				>
					{aplicandoOferta ? "Aplicando..." : "Aplicar oferta"}
				</button>
				<button
					type="button"
					onclick={quitarOfertaGlobal}
					disabled={aplicandoOferta || quitandoOferta}
					class="flex-1 rounded-full border border-rose-300 bg-white px-4 py-2.5 text-sm font-semibold text-rose-600 transition hover:bg-rose-50 disabled:opacity-50"
				>
					{quitandoOferta ? "Quitando..." : "Quitar oferta"}
				</button>
			</div>
		</div>

		{#if ofertaCategoria === "productos-especificos"}
			<div class="mt-4 rounded-xl border border-rose-200 bg-white p-4">
				<div class="mb-3 flex flex-wrap items-center justify-between gap-2">
					<p class="text-sm font-semibold text-slate-600">
						Selecciona los productos
						{#if ofertaProductosSeleccionados.size > 0}
							<span class="ml-1 rounded-full bg-rose-500 px-2 py-0.5 text-xs text-white">
								{ofertaProductosSeleccionados.size} seleccionado{ofertaProductosSeleccionados.size === 1 ? "" : "s"}
							</span>
						{/if}
					</p>
					<div class="flex gap-2">
						<button
							type="button"
							onclick={seleccionarTodosOferta}
							class="text-xs font-semibold text-sky-600 hover:underline"
						>
							Seleccionar todos
						</button>
						<span class="text-slate-300">|</span>
						<button
							type="button"
							onclick={deseleccionarTodosOferta}
							class="text-xs font-semibold text-slate-500 hover:underline"
						>
							Deseleccionar
						</button>
					</div>
				</div>

				<div class="relative mb-3">
					<Icon
						icon="material-symbols:search"
						width="16"
						class="pointer-events-none absolute top-1/2 left-3 -translate-y-1/2 text-slate-400"
					/>
					<input
						type="search"
						placeholder="Buscar producto..."
						bind:value={busquedaOferta}
						class="h-9 w-full rounded-lg border border-slate-200 pl-8 pr-3 text-sm text-slate-700 outline-none focus:border-sky-300"
					/>
				</div>

				<div class="max-h-56 overflow-y-auto">
					{#if productosFiltradosOferta.length === 0}
						<p class="py-2 text-sm text-slate-400">Sin resultados.</p>
					{:else}
						<div class="flex flex-col gap-1">
							{#each productosFiltradosOferta as p (p.id)}
								<label class="flex cursor-pointer items-center gap-3 rounded-lg px-2 py-1.5 transition hover:bg-slate-50">
									<input
										type="checkbox"
										checked={ofertaProductosSeleccionados.has(p.id)}
										onchange={(ev) => alternarProductoOferta(p.id, ev.currentTarget.checked)}
										class="h-4 w-4 shrink-0 rounded border-slate-300"
									/>
									{#if p.imagen}
										<img src={p.imagen} alt="" class="h-9 w-9 shrink-0 rounded-lg object-cover" />
									{/if}
									<div class="min-w-0 flex-1">
										<p class="truncate text-sm font-semibold text-slate-700">{p.Nombre}</p>
										<p class="text-xs text-slate-400">
											${p.precio}
											{#if p.precioAnterior > 0 && p.precioAnterior > p.precio}
												· <span class="text-rose-500">En oferta</span>
											{/if}
										</p>
									</div>
								</label>
							{/each}
						</div>
					{/if}
				</div>
			</div>
		{/if}

		<p class="mt-3 text-xs text-slate-500">
			<strong>Aplicar oferta:</strong> guarda el precio actual como "precio anterior" (tachado) y aplica el descuento como nuevo precio.<br />
			<strong>Quitar oferta:</strong> restaura el precio original para los productos en oferta de la selección.
		</p>
	</div>
	<!-- ===== FIN SECCIÓN OFERTAS ===== -->

	<form
		onsubmit={manejarAgregar}
		class="mt-8 grid grid-cols-1 gap-4 rounded-2xl bg-slate-50 p-6 sm:grid-cols-2"
	>
		<div class="flex flex-col gap-1">
			<label for="nombre" class="text-sm font-semibold text-slate-600">
				Nombre
			</label>
			<input
				id="nombre"
				type="text"
				bind:value={formulario.Nombre}
				required
				class="rounded-lg border border-slate-200 px-3 py-2"
			/>
		</div>

		<fieldset class="flex flex-col gap-1">
			<legend class="text-sm font-semibold text-slate-600">
				Categorías
			</legend>

			<div
				class="flex flex-wrap gap-2 rounded-lg border border-slate-200 bg-white p-2"
			>
				{#each nombresCategorias as nombre}
					<label
						class="flex items-center gap-2 rounded-full px-3 py-1.5 text-sm text-slate-600 ring-1 ring-slate-200"
						class:bg-sky-50={formulario.categorias.includes(nombre)}
						class:ring-sky-300={formulario.categorias.includes(nombre)}
					>
						<input
							type="checkbox"
							checked={formulario.categorias.includes(nombre)}
							onchange={(evento) =>
								alternarCategoriaFormulario(
									nombre,
									evento.currentTarget.checked
								)}
							class="h-4 w-4"
						/>
						{nombre}
					</label>
				{/each}
			</div>

			{#if nombresCategorias.length === 0}
				<p class="text-xs text-slate-400">
					Todavía no hay categorías creadas. Crea una abajo antes de agregar el producto.
				</p>
			{:else}
				<p class="text-xs text-slate-400">
					Puedes elegir varias. La primera que marques será la
					principal.
				</p>
			{/if}
		</fieldset>

		<div class="flex flex-col gap-1">
			<label for="marca" class="text-sm font-semibold text-slate-600">
				Marca
			</label>
			<input
				id="marca"
				type="text"
				placeholder="Ej. Anua, COSRX..."
				bind:value={formulario.marca}
				class="rounded-lg border border-slate-200 px-3 py-2"
			/>
		</div>

		<div class="flex flex-col gap-1">
			<label for="precio" class="text-sm font-semibold text-slate-600">
				Precio (USD)
			</label>
			<input
				id="precio"
				type="text"
				inputmode="decimal"
				placeholder="Ej: 30,50"
				bind:value={formulario.precio}
				required
				class="rounded-lg border border-slate-200 px-3 py-2"
			/>
		</div>

		<div class="flex flex-col gap-1">
			<label for="precioAnterior" class="text-sm font-semibold text-slate-600">
				Precio anterior (USD) <span class="font-normal text-slate-400">— opcional, para mostrar oferta</span>
			</label>
			<input
				id="precioAnterior"
				type="text"
				inputmode="decimal"
				placeholder="Ej: 35,00 (déjalo vacío si no hay oferta)"
				bind:value={formulario.precioAnterior}
				class="rounded-lg border border-slate-200 px-3 py-2"
			/>
		</div>

		<div class="flex flex-col gap-1">
			<label for="stock" class="text-sm font-semibold text-slate-600">
				Stock
			</label>
			<input
				id="stock"
				type="number"
				min="0"
				step="1"
				bind:value={formulario.stock}
				required
				class="rounded-lg border border-slate-200 px-3 py-2"
			/>
		</div>

		<div class="flex items-center gap-2 sm:col-span-2">
			<input
				id="popular"
				type="checkbox"
				bind:checked={formulario.popular}
				class="h-4 w-4 rounded border-slate-300"
			/>
			<label for="popular" class="text-sm font-semibold text-slate-600">
				Marcar como "Más popular" (aparecerá en el filtro de más populares)
			</label>
		</div>

		<div class="flex items-center gap-2 sm:col-span-2">
			<input
				id="nuevoIngreso"
				type="checkbox"
				bind:checked={formulario.nuevoIngreso}
				class="h-4 w-4 rounded border-slate-300"
			/>
			<label
				for="nuevoIngreso"
				class="text-sm font-semibold text-slate-600"
			>
				Mostrar en "New arrivals" de la página principal
			</label>
		</div>

		<div class="flex flex-col gap-1 sm:col-span-2">
			<label for="especificacion" class="text-sm font-semibold text-slate-600">
				Especificación (opcional, ej. "SPF50+ PA++++")
			</label>
			<input
				id="especificacion"
				type="text"
				bind:value={formulario.especificacion}
				class="rounded-lg border border-slate-200 px-3 py-2"
			/>
		</div>

		<div class="flex flex-col gap-1 sm:col-span-2">
			<label for="imagen" class="text-sm font-semibold text-slate-600">
				Imagen del producto
			</label>
			<input
				id="imagen"
				type="file"
				accept="image/*"
				bind:this={inputImagen}
				onchange={manejarSeleccionImagen}
				class="rounded-lg border border-slate-200 px-3 py-2 file:mr-3 file:rounded-full file:border-0 file:bg-slate-200 file:px-4 file:py-2 file:text-sm file:font-semibold file:text-slate-700 hover:file:bg-slate-300"
			/>

			{#if vistaPreviaImagen}
				<div class="mt-2 flex items-center gap-3">
					<img
						src={vistaPreviaImagen}
						alt="Vista previa"
						class="h-20 w-20 rounded-lg object-cover"
					/>
					<button
						type="button"
						onclick={limpiarImagenSeleccionada}
						class="text-xs font-semibold text-red-600 hover:underline"
					>
						Quitar imagen
					</button>
				</div>
			{/if}
		</div>

		<div class="flex flex-col gap-1 sm:col-span-2">
			<label for="descripcion" class="text-sm font-semibold text-slate-600">
				Descripción
			</label>
			<textarea
				id="descripcion"
				rows="3"
				bind:value={formulario.descripcion}
				class="rounded-lg border border-slate-200 px-3 py-2"
			></textarea>
		</div>

		<div class="flex flex-col gap-1 sm:col-span-2">
			<label for="ingredientes" class="text-sm font-semibold text-slate-600">
				Ingredientes (opcional)
			</label>
			<textarea
				id="ingredientes"
				rows="3"
				placeholder="Aqua, Niacinamide, Centella Asiatica Extract..."
				bind:value={formulario.ingredientes}
				class="rounded-lg border border-slate-200 px-3 py-2"
			></textarea>
		</div>

		<div class="flex flex-col gap-1 sm:col-span-2">
			<label for="modoDeUso" class="text-sm font-semibold text-slate-600">
				Modo de uso (opcional)
			</label>
			<textarea
				id="modoDeUso"
				rows="3"
				placeholder="Aplicar sobre el rostro limpio, en las mañanas y noches..."
				bind:value={formulario.modoDeUso}
				class="rounded-lg border border-slate-200 px-3 py-2"
			></textarea>
		</div>

		<div class="sm:col-span-2">
			<button
				type="submit"
				disabled={guardando}
				class="rounded-full bg-slate-700 px-6 py-3 font-semibold text-white transition hover:bg-slate-600 disabled:opacity-50"
			>
				{subiendoImagen
					? "Subiendo imagen..."
					: guardando
						? "Agregando..."
						: "Agregar producto"}
			</button>
		</div>
	</form>

<div class="mt-10 rounded-2xl bg-slate-50 p-6">
		<div class="mb-5 flex items-end justify-between gap-3">
			<div>
				<p class="font-Manrope text-2xl text-slate-700">Categorías</p>
				<p class="text-sm text-slate-500">
					Edita la imagen y la descripción que verán los clientes.
				</p>
			</div>
			{#if categoriaEditandoId}
				<button
					type="button"
					onclick={resetearFormularioCategoria}
					class="rounded-full border border-slate-300 bg-white px-4 py-2 text-sm font-semibold text-slate-700 hover:border-slate-400"
				>
					Nueva categoría
				</button>
			{/if}
		</div>

		<form onsubmit={manejarGuardarCategoria} class="grid gap-4 md:grid-cols-2">
			{#if avisoCategoria}
				<div
					class="rounded-xl bg-green-50 px-4 py-3 text-sm text-green-700 md:col-span-2"
				>
					{avisoCategoria}
				</div>
			{/if}

			<div class="flex flex-col gap-1 md:col-span-2">
				<label for="categoria-nombre" class="text-sm font-semibold text-slate-600">
					Nombre de la categoría
				</label>
				<input
					id="categoria-nombre"
					type="text"
					bind:value={formularioCategoria.nombre}
					class="rounded-lg border border-slate-200 bg-white px-3 py-2"
				/>

				{#if categoriaEditandoId && formularioCategoria.nombre.trim() !== nombreCategoriaOriginal}
					<p class="text-xs text-amber-700">
						Al guardar, los productos que están en «{nombreCategoriaOriginal}»
						pasarán a «{formularioCategoria.nombre.trim()}».
					</p>
				{/if}
			</div>

			<div class="flex flex-col gap-1 md:col-span-2">
				<label for="categoria-descripcion" class="text-sm font-semibold text-slate-600">
					Descripción
				</label>
				<textarea
					id="categoria-descripcion"
					rows="3"
					bind:value={formularioCategoria.descripcion}
					class="rounded-lg border border-slate-200 px-3 py-2"
				></textarea>
			</div>

			<div class="flex flex-col gap-1 md:col-span-2">
				<label for="categoria-imagen" class="text-sm font-semibold text-slate-600">
					Imagen de la categoría
				</label>
				<input
					id="categoria-imagen"
					type="file"
					accept="image/*"
					bind:this={inputImagenCategoria}
					onchange={manejarSeleccionImagenCategoria}
					class="rounded-lg border border-slate-200 px-3 py-2 file:mr-3 file:rounded-full file:border-0 file:bg-slate-200 file:px-4 file:py-2 file:text-sm file:font-semibold file:text-slate-700 hover:file:bg-slate-300"
				/>

				{#if vistaPreviaImagenCategoria}
					<div class="mt-2 flex items-center gap-3">
						<img
							src={vistaPreviaImagenCategoria}
							alt="Vista previa categoría"
							class="h-20 w-20 rounded-lg object-cover"
						/>
						<button
							type="button"
							onclick={limpiarImagenSeleccionadaCategoria}
							class="text-xs font-semibold text-red-600 hover:underline"
						>
							Quitar imagen
						</button>
					</div>
				{/if}
			</div>

			<div class="md:col-span-2">
				<button
					type="submit"
					disabled={guardandoCategoria}
					class="rounded-full bg-slate-700 px-6 py-3 font-semibold text-white transition hover:bg-slate-600 disabled:opacity-50"
				>
					{subiendoImagenCategoria
						? "Subiendo imagen..."
						: guardandoCategoria
							? "Guardando..."
							: categoriaEditandoId
								? "Guardar cambios"
								: "Guardar categoría"}
				</button>
			</div>
		</form>

		<div class="mt-8">
			{#if categorias.length === 0}
				<p class="text-sm text-slate-500">Todavía no hay categorías guardadas.</p>
			{:else}
				<div class="grid gap-3 md:grid-cols-2 xl:grid-cols-3">
					{#each categorias as categoria (categoria.id)}
						<div class="rounded-2xl border border-slate-200 bg-white p-4">
							<div class="flex items-start gap-3">
								{#if categoria.imagen}
									<img
										src={categoria.imagen}
										alt={categoria.nombre}
										class="h-16 w-16 rounded-xl object-cover"
									/>
								{:else}
									<div class="h-16 w-16 rounded-xl bg-slate-100"></div>
								{/if}
								<div class="flex-1">
									<p class="font-semibold text-slate-700">{categoria.nombre}</p>
									<p class="mt-1 line-clamp-2 text-sm text-slate-500">{categoria.descripcion || "Sin descripción"}</p>
								</div>
							</div>
							<div class="mt-4 flex justify-end gap-2">
								<button
									type="button"
									onclick={() => prepararEdicionCategoria(categoria)}
									class="rounded-full bg-sky-50 px-3 py-1.5 text-xs font-semibold text-sky-700 hover:bg-sky-100"
								>
									Editar
								</button>

								<button
									type="button"
									onclick={() => manejarEliminarCategoria(categoria)}
									class="rounded-full bg-red-50 px-3 py-1.5 text-xs font-semibold text-red-600 hover:bg-red-100"
								>
									Eliminar
								</button>
							</div>
						</div>
					{/each}
				</div>
			{/if}
		</div>
	</div>

	<div class="mt-10">
		<div class="mb-4 flex items-center justify-between gap-3">
			<p class="font-Manrope text-2xl text-slate-700">Productos</p>

			<div class="relative w-full max-w-sm">
				<Icon
					icon="material-symbols:search"
					width="20"
					class="pointer-events-none absolute top-1/2 left-4 -translate-y-1/2 text-slate-400"
				/>
				<input
					type="search"
					placeholder="Buscar por nombre, marca o categoría..."
					aria-label="Buscar productos"
					bind:value={busquedaProducto}
					class="h-11 w-full rounded-full border border-slate-200 bg-white pr-4 pl-11 text-sm text-slate-700 outline-none transition focus:border-sky-300 focus:bg-white"
				/>
			</div>
		</div>

		{#if cargando}
			<p class="text-slate-500">Cargando productos...</p>
		{:else if productos.length === 0}
			<p class="text-slate-500">No hay productos en el inventario.</p>
		{:else if productosFiltrados.length === 0}
			<p class="text-slate-500">
				No hay productos que coincidan con «{busquedaProducto}».
			</p>
		{:else}
			<div class="overflow-x-auto">
				<table class="w-full min-w-180 table-auto border-collapse text-left text-sm">
					<thead>
						<tr class="border-b border-slate-200 text-slate-500">
							<th class="py-2 pr-4">Imagen</th>
							<th class="py-2 pr-4">Nombre</th>
							<th class="py-2 pr-4">Categorías</th>
							<th class="py-2 pr-4">Marca</th>
							<th class="py-2 pr-4">Precio actual</th>
							<th class="py-2 pr-4">Precio anterior</th>
							<th class="py-2 pr-4">Stock</th>
							<th class="py-2 pr-4">Popular</th>
							<th class="py-2 pr-4">New arrivals</th>
							<th class="py-2 pr-4">Descripción</th>
							<th class="py-2 pr-4">Ingredientes</th>
							<th class="py-2 pr-4">Modo de uso</th>
							<th class="py-2 pr-4"></th>
						</tr>
					</thead>
					<tbody>
						{#each productosFiltrados as producto (producto.id)}
							<tr class="border-b border-slate-100 align-top">
								<td class="py-3 pr-4">
									{#if producto.imagen}
										<img
											src={producto.imagen}
											alt={producto.Nombre}
											class="h-14 w-14 rounded-lg object-cover"
										/>
									{:else}
										<div
											class="h-14 w-14 rounded-lg bg-slate-100"
										></div>
									{/if}
								</td>
								<td class="py-3 pr-4 font-semibold text-slate-700">
									{producto.Nombre}
								</td>
								<td class="py-3 pr-4">
									<div class="flex w-48 flex-col gap-1">
										{#each opcionesTipo(producto.Tipo) as nombre}
											<label
												class="flex items-center gap-2 text-xs text-slate-600"
											>
												<input
													type="checkbox"
													checked={categoriasDe(producto).includes(
														nombre
													)}
													onchange={(evento) =>
														alternarCategoriaProducto(
															producto,
															nombre,
															evento.currentTarget.checked
														)}
													class="h-3.5 w-3.5 shrink-0"
												/>
												{nombre}
											</label>
										{/each}
									</div>
								</td>
								<td class="py-3 pr-4">
									<input
										type="text"
										placeholder="Marca"
										value={cambiosPorGuardar[producto.id]?.marca ??
											producto.marca}
										oninput={(evento) =>
											actualizarCampoPendiente(
												producto.id,
												"marca",
												(evento.target as HTMLInputElement).value
											)}
										class="w-28 rounded-lg border border-slate-200 px-2 py-1 text-slate-700"
									/>
								</td>
								<td class="py-3 pr-4">
									<div class="flex items-center gap-1">
										<span class="text-slate-500">$</span>
										<!-- Texto con teclado decimal: un campo numérico
										borraba lo escrito al llegar a "30," o "30."
										y no aceptaba la coma. -->
										<input
											type="text"
											inputmode="decimal"
											aria-label="Precio de {producto.Nombre}"
											aria-invalid={preciosInvalidos[producto.id] ?? false}
											value={producto.precio}
											oninput={(evento) =>
												cambiarPrecioEnTabla(
													producto.id,
													(evento.target as HTMLInputElement).value
												)}
											class="w-20 rounded-lg border px-2 py-1 text-slate-700 {preciosInvalidos[
												producto.id
											]
												? 'border-red-400 bg-red-50'
												: 'border-slate-200'}"
										/>
									</div>
								</td>
								<td class="py-3 pr-4">
									<div class="flex items-center gap-1">
										<span class="text-slate-500">$</span>
										<input
											type="text"
											inputmode="decimal"
											aria-label="Precio anterior de {producto.Nombre}"
											aria-invalid={preciosAnterioresInvalidos[producto.id] ?? false}
											value={cambiosPorGuardar[producto.id]?.precioAnterior !== undefined
												? (cambiosPorGuardar[producto.id].precioAnterior || "")
												: (producto.precioAnterior || "")}
											placeholder="0"
											oninput={(evento) =>
												cambiarPrecioAnteriorEnTabla(
													producto.id,
													(evento.target as HTMLInputElement).value
												)}
											class="w-20 rounded-lg border px-2 py-1 text-slate-700 {preciosAnterioresInvalidos[
												producto.id
											]
												? 'border-red-400 bg-red-50'
												: producto.precioAnterior > 0 && producto.precioAnterior > producto.precio
													? 'border-rose-300 bg-rose-50'
													: 'border-slate-200'}"
										/>
									</div>
									{#if ((cambiosPorGuardar[producto.id]?.precioAnterior ?? producto.precioAnterior) || 0) > 0}
										<p class="mt-0.5 text-xs text-rose-500">En oferta</p>
									{/if}
								</td>
								<td class="py-3 pr-4">
									<input
										type="number"
										min="0"
										value={cambiosPorGuardar[producto.id]?.stock ??
											producto.stock}
										oninput={(evento) =>
											actualizarCampoPendiente(
												producto.id,
												"stock",
												Number(
													(evento.target as HTMLInputElement)
														.value
												) || 0
											)}
										class="w-20 rounded-lg border border-slate-200 px-2 py-1 text-slate-700"
									/>
								</td>
								<td class="py-3 pr-4 text-center">
									<input
										type="checkbox"
										checked={cambiosPorGuardar[producto.id]?.popular ??
											producto.popular}
										onchange={(evento) =>
											actualizarCampoPendiente(
												producto.id,
												"popular",
												(evento.target as HTMLInputElement).checked
											)}
										class="h-4 w-4 rounded border-slate-300"
									/>
								</td>
								<td class="py-3 pr-4 text-center">
									<input
										type="checkbox"
										checked={cambiosPorGuardar[producto.id]
											?.nuevoIngreso ?? producto.nuevoIngreso}
										onchange={(evento) =>
											actualizarCampoPendiente(
												producto.id,
												"nuevoIngreso",
												(evento.target as HTMLInputElement).checked
											)}
										class="h-4 w-4 rounded border-slate-300"
									/>
								</td>
								<td class="py-3 pr-4">
									<textarea
										rows="3"
										placeholder="Descripción"
										value={cambiosPorGuardar[producto.id]?.descripcion ??
											producto.descripcion}
										oninput={(evento) =>
											actualizarCampoPendiente(
												producto.id,
												"descripcion",
												(evento.target as HTMLTextAreaElement).value
											)}
										class="w-56 resize-y rounded-lg border border-slate-200 px-2 py-1 text-slate-700"
									></textarea>
								</td>
								<td class="py-3 pr-4">
									<textarea
										rows="3"
										placeholder="Ingredientes"
										value={cambiosPorGuardar[producto.id]?.ingredientes ??
											producto.ingredientes}
										oninput={(evento) =>
											actualizarCampoPendiente(
												producto.id,
												"ingredientes",
												(evento.target as HTMLTextAreaElement).value
											)}
										class="w-56 resize-y rounded-lg border border-slate-200 px-2 py-1 text-slate-700"
									></textarea>
								</td>
								<td class="py-3 pr-4">
									<textarea
										rows="3"
										placeholder="Modo de uso"
										value={cambiosPorGuardar[producto.id]?.modoDeUso ??
											producto.modoDeUso}
										oninput={(evento) =>
											actualizarCampoPendiente(
												producto.id,
												"modoDeUso",
												(evento.target as HTMLTextAreaElement).value
											)}
										class="w-56 resize-y rounded-lg border border-slate-200 px-2 py-1 text-slate-700"
									></textarea>
								</td>
								<td class="py-3 pr-4">
									<div class="flex items-center gap-2">
										<button
											type="button"
											onclick={() => abrirMedios(producto)}
											class="whitespace-nowrap rounded-full bg-sky-50 px-3 py-1 text-xs font-semibold text-sky-700 transition hover:bg-sky-100"
										>
											Fotos y tonos
											{#if producto.imagenes.length || producto.tonos.length}
												({producto.imagenes.length + producto.tonos.length})
											{/if}
										</button>
										<button
											type="button"
											onclick={() =>
												manejarGuardarProducto(producto.id)}
											disabled={!cambiosPorGuardar[producto.id]}
											class="rounded-full bg-slate-200 px-3 py-1 text-xs font-semibold text-slate-700 transition hover:bg-slate-300 disabled:opacity-40"
										>
											Guardar
										</button>
										<button
											type="button"
											onclick={() =>
												manejarEliminar(
													producto.id,
													producto.Nombre,
													producto.imagen
												)}
											class="rounded-full bg-red-50 px-3 py-1 text-xs font-semibold text-red-600 transition hover:bg-red-100"
										>
											Eliminar
										</button>
									</div>
								</td>
							</tr>
						{/each}
					</tbody>
				</table>
			</div>
		{/if}
	</div>
</section>

{#if productoEditandoMedios}
	<div
		class="fixed inset-0 z-50 flex items-start justify-center overflow-y-auto bg-slate-900/40 p-4 backdrop-blur-sm"
	>
		<div class="my-8 w-full max-w-2xl rounded-2xl bg-white p-6 shadow-2xl">
			<div class="flex items-start justify-between gap-3">
				<div>
					<p class="font-Manrope text-xl text-slate-700">
						Fotos y tonos
					</p>
					<p class="text-sm text-slate-500">
						{productoEditandoMedios.Nombre}
					</p>
				</div>

				<button
					type="button"
					onclick={cerrarMedios}
					aria-label="Cerrar"
					class="text-slate-400 transition hover:text-slate-600"
				>
					<Icon icon="material-symbols:close-rounded" width="22" />
				</button>
			</div>

			<!-- Foto principal -->
			<div class="mt-5 flex items-center gap-3 rounded-xl bg-slate-50 p-3">
				<img
					src={imagenPrincipalEdicion}
					alt=""
					class="h-16 w-16 shrink-0 rounded-lg object-cover"
				/>
				<div class="min-w-0">
					<p class="text-sm font-semibold text-slate-700">
						Foto principal
					</p>
					<p class="text-xs text-slate-500">
						Es la que se ve en el catálogo y al compartir el link.
					</p>
					<input
						type="file"
						accept="image/*"
						aria-label="Cambiar foto principal"
						bind:this={inputPrincipal}
						onchange={cambiarImagenPrincipal}
						disabled={subiendoMedios}
						class="mt-2 text-sm"
					/>
				</div>
			</div>

			<!-- Galería -->
			<div class="mt-6">
				<p class="text-sm font-semibold text-slate-600">
					Fotos adicionales
				</p>
				<p class="mt-1 text-xs text-slate-500">
					El cliente pasa entre ellas con las flechas en la ficha del
					producto.
				</p>

				{#if galeriaEdicion.length > 0}
					<div class="mt-3 flex flex-wrap gap-2">
						{#each galeriaEdicion as imagen (imagen)}
							<div class="relative">
								<img
									src={imagen}
									alt=""
									class="h-20 w-20 rounded-lg object-cover ring-1 ring-slate-200"
								/>
								<button
									type="button"
									aria-label="Quitar esta foto"
									onclick={() => quitarDeGaleria(imagen)}
									class="absolute -right-1.5 -top-1.5 flex h-6 w-6 items-center justify-center rounded-full bg-red-500 text-white shadow transition hover:bg-red-600"
								>
									<Icon
										icon="material-symbols:close-rounded"
										width="15"
									/>
								</button>
							</div>
						{/each}
					</div>
				{/if}

				<input
					type="file"
					accept="image/*"
					multiple
					bind:this={inputGaleria}
					onchange={subirAGaleria}
					disabled={subiendoMedios}
					class="mt-3 text-sm"
				/>
			</div>

			<!-- Tonos -->
			<div class="mt-8">
				<p class="text-sm font-semibold text-slate-600">
					Tonos o colores disponibles
				</p>
				<p class="mt-1 text-xs text-slate-500">
					Aparecen como círculos debajo de la foto. Al tocar uno, se
					muestra la foto de ese tono.
				</p>

				{#if tonosEdicion.length > 0}
					<div class="mt-3 flex flex-col gap-3">
						{#each tonosEdicion as tono, indice (tono.imagen)}
							<div
								class="flex items-center gap-3 rounded-xl border border-slate-200 p-3"
							>
								<img
									src={tono.imagen}
									alt=""
									class="h-14 w-14 shrink-0 rounded-lg object-cover"
								/>

								<div class="flex min-w-0 flex-1 flex-col gap-2">
									<input
										type="text"
										bind:value={tonosEdicion[indice].nombre}
										placeholder="Nombre del tono"
										class="rounded-lg border border-slate-200 px-3 py-1.5 text-sm"
									/>

									<label
										class="flex items-center gap-2 text-xs text-slate-500"
									>
										Color del círculo
										<input
											type="color"
											value={tono.color || "#cccccc"}
											onchange={(evento) =>
												(tonosEdicion[indice].color =
													evento.currentTarget.value)}
											class="h-7 w-12 rounded border border-slate-200"
										/>
										{#if tono.color}
											<button
												type="button"
												onclick={() =>
													(tonosEdicion[indice].color = "")}
												class="text-slate-400 underline hover:text-slate-600"
											>
												usar la foto
											</button>
										{:else}
											<span class="text-slate-400">
												(sin color: se usa la foto)
											</span>
										{/if}
									</label>
								</div>

								<button
									type="button"
									aria-label="Quitar este tono"
									onclick={() => quitarTono(indice)}
									class="shrink-0 rounded-full bg-red-50 px-3 py-1 text-xs font-semibold text-red-600 hover:bg-red-100"
								>
									Quitar
								</button>
							</div>
						{/each}
					</div>
				{/if}

				<input
					type="file"
					accept="image/*"
					bind:this={inputTono}
					onchange={subirTono}
					disabled={subiendoMedios}
					class="mt-3 text-sm"
				/>
				<p class="mt-1 text-xs text-slate-400">
					Sube la foto del producto en ese tono.
				</p>
			</div>

			{#if progresoMedios}
				<p class="mt-4 text-sm text-slate-500">{progresoMedios}</p>
			{/if}

			{#if error}
				<div
					class="mt-4 rounded-xl bg-red-50 px-4 py-3 text-sm text-red-700"
				>
					{error}
				</div>
			{/if}

			<div class="mt-6 flex justify-end gap-3">
				<button
					type="button"
					onclick={cerrarMedios}
					class="h-11 rounded-full px-5 font-semibold text-slate-600 transition hover:bg-slate-100"
				>
					Cancelar
				</button>

				<button
					type="button"
					onclick={guardarMedios}
					disabled={guardandoMedios || subiendoMedios}
					class="h-11 rounded-full bg-slate-700 px-6 font-semibold text-white transition hover:bg-slate-600 disabled:opacity-60"
				>
					{guardandoMedios ? "Guardando..." : "Guardar"}
				</button>
			</div>
		</div>
	</div>
{/if}
