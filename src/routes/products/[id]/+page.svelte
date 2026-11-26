<script lang="ts">
	import { page } from "$app/state";
	import { browser } from "$app/environment";
	import { fade, fly } from "svelte/transition";
	import Icon from "@iconify/svelte";
	import { cubicOut } from "svelte/easing";
	import type { ScrollTrigger } from "gsap/ScrollTrigger";
	import {
		convertirUSDaVES,
		formatearUSD,
		formatearVES,
		formatearFecha,
	} from "$lib/utils/moneda";
	import { carrito } from "$lib/cart";
	import Tarjeta from "$lib/components/tarjeta.svelte";
	import {
		categoriasDeProducto,
		galeriaDeProducto,
		productoEnCategoria,
	} from "$lib/inventario";

	// gsap y gsap/ScrollTrigger no traen "type": "module" en su package.json
	// y en el servidor (SSR en Vercel) Node no logra resolverlos bien vía
	// import estático. Como esta animación solo tiene sentido en el
	// navegador, se cargan de forma dinámica y solo del lado del cliente.
	let gsapModulo: (typeof import("gsap"))["gsap"] | null = null;
	let scrollTriggerModulo: typeof ScrollTrigger | null = null;

	const gsapCargado = browser
		? Promise.all([import("gsap"), import("gsap/ScrollTrigger")]).then(
				([mod, stMod]) => {
					gsapModulo = mod.gsap;
					scrollTriggerModulo = stMod.ScrollTrigger;
					gsapModulo.registerPlugin(scrollTriggerModulo);
				},
			)
		: Promise.resolve();

	let { data } = $props();

	// Se escapa "<" por la misma razón que en +layout.svelte: un texto
	// del panel no debe poder cerrar la etiqueta <script> e inyectar código.
	const productoSchemaJson = $derived(
		data.productoSchema
			? JSON.stringify(data.productoSchema).replaceAll("<", "\\u003c")
			: null,
	);
	const breadcrumbSchemaJson = $derived(
		data.breadcrumbSchema
			? JSON.stringify(data.breadcrumbSchema).replaceAll("<", "\\u003c")
			: null,
	);

	const product = $derived(
		(data.productos ?? []).find(
			(producto) => producto.id === page.params.id,
		),
	);

	// Se recomienda lo que comparta al menos una categoría con el
	// producto que se está viendo.
	const recomendados = $derived(
		product
			? (data.productos ?? [])
					.filter(
						(otro) =>
							otro.id !== product.id &&
							categoriasDeProducto(product).some((categoria) =>
								productoEnCategoria(otro, categoria),
							),
					)
					.slice(0, 4)
			: [],
	);

	const precioBolivares = $derived(
		product && data.tasaBCV
			? convertirUSDaVES(product.precio, data.tasaBCV.promedio)
			: null,
	);

	let cantidad = $state(1);
	let mensaje = $state("");

	/** Cuál de las dos pestañas (ingredientes / modo de uso) está abierta. */
	let pestañaActiva = $state<"ingredientes" | "modoDeUso" | null>(null);

	function alternarPestaña(pestaña: "ingredientes" | "modoDeUso") {
		pestañaActiva = pestañaActiva === pestaña ? null : pestaña;
	}

	// Al cambiar de producto se cierra cualquier pestaña que haya
	// quedado abierta del producto anterior.
	$effect(() => {
		page.params.id;
		pestañaActiva = null;
	});

	const agotado = $derived((product?.stock ?? 0) <= 0);

	function restar() {
		if (cantidad > 1) {
			cantidad--;
		}
	}

	function sumar() {
		if (product && cantidad >= product.stock) {
			return;
		}
		cantidad++;
	}

	/* ---------------- Reseñas internas (1 a 5 estrellas) ---------------- */

	let calificacionSeleccionada = $state(0);
	let calificacionHover = $state(0);
	let enviandoResena = $state(false);
	let resenaEnviada = $state(false);
	let errorResena = $state("");
	let conteoResenasLocal = $state<number | null>(null);

	const conteoResenasMostrado = $derived(
		conteoResenasLocal ?? product?.cantidadResenas ?? 0,
	);

	// Al cambiar de producto se reinicia el widget de reseña y se revisa
	// si esta clienta ya calificó este producto desde este navegador.
	$effect(() => {
		const id = product?.id;
		if (!id) return;

		calificacionSeleccionada = 0;
		calificacionHover = 0;
		errorResena = "";
		conteoResenasLocal = null;
		resenaEnviada = browser
			? localStorage.getItem(`moonbeauty-resena-${id}`) === "1"
			: false;
	});

	async function enviarResena() {
		if (!product || !calificacionSeleccionada || enviandoResena) return;

		enviandoResena = true;
		errorResena = "";

		try {
			const respuesta = await fetch("/api/resenas", {
				method: "POST",
				headers: { "Content-Type": "application/json" },
				body: JSON.stringify({
					productoId: product.id,
					calificacion: calificacionSeleccionada,
				}),
			});

			const resultado = await respuesta.json();

			if (!respuesta.ok || !resultado.ok) {
				throw new Error(resultado.error ?? "No se pudo enviar la reseña.");
			}

			conteoResenasLocal = (product.cantidadResenas ?? 0) + 1;
			resenaEnviada = true;

			if (browser) {
				try {
					localStorage.setItem(`moonbeauty-resena-${product.id}`, "1");
				} catch {
					// Sin acceso a localStorage: la reseña ya se guardó igual,
					// solo no se recuerda para la próxima visita.
				}
			}
		} catch (error) {
			errorResena =
				error instanceof Error
					? error.message
					: "No se pudo enviar la reseña.";
		} finally {
			enviandoResena = false;
		}
	}

	function agregarAlCarrito() {
		if (!product || agotado) {
			return;
		}

		const seAgrego = carrito.agregar(product, cantidad);

		mensaje = seAgrego
			? `${cantidad} producto${cantidad > 1 ? "s" : ""} agregado${cantidad > 1 ? "s" : ""} al carrito`
			: `Solo queda${product.stock === 1 ? "" : "n"} ${product.stock} unidad${product.stock === 1 ? "" : "es"} disponible${product.stock === 1 ? "" : "s"} de este producto.`;

		cantidad = 1;

		setTimeout(() => {
			mensaje = "";
		}, 2500);
	}

	/* ---------------- Galería de fotos y tonos ---------------- */

	// Todas las fotos: la principal, las de la galería y las de cada
	// tono, sin repetir. Es por donde se mueven las flechas.
	const galeria = $derived(product ? galeriaDeProducto(product) : []);
	const tonos = $derived(product?.tonos ?? []);

	let indiceImagen = $state(0);

	// Al cambiar de producto se vuelve a la primera foto.
	$effect(() => {
		page.params.id;
		indiceImagen = 0;
	});

	const imagenActual = $derived(
		galeria[Math.min(indiceImagen, galeria.length - 1)] ??
			product?.imagen ??
			"",
	);

	function moverGaleria(direccion: -1 | 1) {
		if (galeria.length === 0) return;

		// Da la vuelta al llegar al final.
		indiceImagen =
			(indiceImagen + direccion + galeria.length) % galeria.length;
	}

	function elegirTono(tono: { imagen: string }) {
		const indice = galeria.indexOf(tono.imagen);
		if (indice >= 0) indiceImagen = indice;
	}

	const tonoActivo = $derived(
		tonos.find((tono) => tono.imagen === imagenActual) ?? null,
	);

	let zoomActivo = $state(false);
	let posicionX = $state(50);
	let posicionY = $state(50);

	function moverZoom(event: MouseEvent) {
		const elemento = event.currentTarget as HTMLElement;
		const rectangulo = elemento.getBoundingClientRect();

		posicionX =
			((event.clientX - rectangulo.left) / rectangulo.width) * 100;
		posicionY =
			((event.clientY - rectangulo.top) / rectangulo.height) * 100;
	}

	function activarZoom() {
		// En celulares y tablets el toque dispara mouseenter y dejaba la
		// foto ampliada; el zoom queda solo para mouse o trackpad.
		if (!window.matchMedia("(hover: hover) and (pointer: fine)").matches) return;

		zoomActivo = true;
	}

	function desactivarZoom() {
		zoomActivo = false;
		posicionX = 50;
		posicionY = 50;
	}

	let grillaRecomendados = $state<HTMLDivElement | null>(null);

	// Misma entrada diagonal en cascada que usan /products y /categorias:
	// las tarjetas ya visibles animan de inmediato, el resto aparece a
	// medida que se hace scroll hacia ellas.
	$effect(() => {
		const contenedor = grillaRecomendados;
		recomendados; // se lee para que el efecto se vuelva a ejecutar

		if (!contenedor) return;

		const tarjetas = Array.from(contenedor.children) as HTMLElement[];
		if (!tarjetas.length) return;

		let cancelado = false;
		let triggers: ScrollTrigger[] = [];

		gsapCargado.then(() => {
			if (cancelado || !gsapModulo || !scrollTriggerModulo) return;

			const prefiereMenosMovimiento = window.matchMedia(
				"(prefers-reduced-motion: reduce)",
			).matches;

			if (prefiereMenosMovimiento) {
				gsapModulo.set(tarjetas, { opacity: 1, x: 0, y: 0 });
				return;
			}

			gsapModulo.set(tarjetas, { opacity: 0, x: -40, y: 50 });

			triggers = scrollTriggerModulo.batch(tarjetas, {
				start: "top 88%",
				once: true,
				onEnter: (lote) => {
					gsapModulo!.to(lote, {
						opacity: 1,
						x: 0,
						y: 0,
						duration: 0.8,
						ease: "power3.out",
						stagger: 0.09,
					});
				},
			});
		});

		return () => {
			cancelado = true;
			triggers.forEach((trigger) => trigger.kill());
		};
	});
</script>

<svelte:head>
	<title>
		{product
			? `${product.marca ? `${product.marca} ` : ""}${product.Nombre} · Moon Beauty`
			: "Producto | Moon Beauty"}
	</title>

	{#if productoSchemaJson}
		<!-- eslint-disable-next-line svelte/no-at-html-tags -->
		{@html `<script type="application/ld+json">${productoSchemaJson}</scr` + `ipt>`}
	{/if}
	{#if breadcrumbSchemaJson}
		<!-- eslint-disable-next-line svelte/no-at-html-tags -->
		{@html `<script type="application/ld+json">${breadcrumbSchemaJson}</scr` + `ipt>`}
	{/if}
</svelte:head>

<section class="bg-gray-50">
	{#if product}
	{#key product.id}
		<div
			class="mx-auto flex max-w-7xl flex-col gap-8 px-4 py-8
		sm:px-6
		md:gap-10 md:px-8
		lg:flex-row lg:items-start lg:gap-14 lg:px-12 lg:py-16
		xl:gap-20
		2xl:max-w-[1600px]"
		>
			<div
				class="w-full flex-1"
				in:fly={{ y: 24, duration: 600, easing: cubicOut }}
			>
				<div
					role="presentation"
					class="relative aspect-4/5 w-full cursor-zoom-in overflow-hidden rounded-3xl hover:border hover:border-black/40 sm:aspect-4/3 lg:aspect-auto lg:h-180"
					onmousemove={moverZoom}
					onmouseenter={activarZoom}
					onmouseleave={desactivarZoom}
				>
					{#key imagenActual}
						<img
							src={imagenActual}
							alt={product.marca ? `${product.marca} ${product.Nombre}` : product.Nombre}
							draggable="false"
							in:fade={{ duration: 220 }}
							class="absolute inset-0 h-full w-full select-none object-cover transition-transform duration-200 ease-out"
							class:scale-[2.5]={zoomActivo}
							style:transform-origin={`${posicionX}% ${posicionY}%`}
						/>
					{/key}

					{#if galeria.length > 1}
						<button
							type="button"
							aria-label="Foto anterior"
							onclick={() => moverGaleria(-1)}
							class="absolute left-3 top-1/2 z-10 flex h-11 w-11 -translate-y-1/2 items-center justify-center rounded-full bg-white/90 text-slate-700 shadow-lg transition hover:scale-110 hover:bg-white active:scale-95"
						>
							<Icon
								icon="material-symbols:chevron-left-rounded"
								width="28"
							/>
						</button>

						<button
							type="button"
							aria-label="Foto siguiente"
							onclick={() => moverGaleria(1)}
							class="absolute right-3 top-1/2 z-10 flex h-11 w-11 -translate-y-1/2 items-center justify-center rounded-full bg-white/90 text-slate-700 shadow-lg transition hover:scale-110 hover:bg-white active:scale-95"
						>
							<Icon
								icon="material-symbols:chevron-right-rounded"
								width="28"
							/>
						</button>

						<div
							class="absolute bottom-4 left-1/2 z-10 flex -translate-x-1/2 gap-1.5"
						>
							{#each galeria as _, indice}
								<button
									type="button"
									aria-label="Ver foto {indice + 1}"
									onclick={() => (indiceImagen = indice)}
									class="h-2 w-2 rounded-full transition {indice ===
									indiceImagen
										? 'bg-white'
										: 'bg-white/50 hover:bg-white/80'}"
								></button>
							{/each}
						</div>
					{/if}
				</div>

				{#if tonos.length > 0}
					<div class="mt-5">
						<p class="text-sm font-semibold text-slate-600">
							Tonos disponibles{tonoActivo
								? `: ${tonoActivo.nombre}`
								: ""}
						</p>

						<div class="mt-3 flex flex-wrap gap-3">
							{#each tonos as tono (tono.imagen)}
								{@const activo = tonoActivo === tono}
								<button
									type="button"
									onclick={() => elegirTono(tono)}
									title={tono.nombre}
									aria-label="Ver el tono {tono.nombre}"
									aria-pressed={activo}
									class="h-11 w-11 overflow-hidden rounded-full ring-2 ring-offset-2 transition hover:scale-110 {activo
										? 'ring-slate-700'
										: 'ring-slate-200'}"
								>
									{#if tono.color}
										<span
											class="block h-full w-full"
											style:background-color={tono.color}
										></span>
									{:else}
										<img
											src={tono.imagen}
											alt=""
											class="h-full w-full object-cover"
										/>
									{/if}
								</button>
							{/each}
						</div>
					</div>
				{/if}
			</div>

			<div
				class="w-full lg:w-1/2 lg:pt-4 flex flex-col"
				in:fly={{ y: 24, duration: 600, delay: 150, easing: cubicOut }}
			>
				{#if product.marca}
					<p
						class="font-Manrope text-sm font-semibold uppercase tracking-[0.15em] text-slate-400"
					>
						{product.marca}
					</p>
				{/if}

				<h1
					class="font-Manrope text-3xl leading-tight text-gray-600
			sm:text-4xl
			lg:text-5xl
			2xl:text-6xl"
				>
					{product.Nombre}
				</h1>

				{#if product.especificacion}
					<p
						class="font-Manrope text-base text-slate-400
				sm:text-lg
				lg:text-xl"
					>
						{product.especificacion}
					</p>
				{/if}

				<div class="bg-slate-700 h-px w-24 my-8"></div>

				<div class="gap-4 sm:flex-row sm:flex-wrap">
					{#if product.precioAnterior > 0 && product.precioAnterior > product.precio}
						<div class="flex items-stretch gap-3">
							<div class="rounded-4xl bg-rose-50 px-5 py-4 sm:min-w-52">
								<div class="flex items-baseline gap-3">
									<p class="font-Manrope text-2xl font-bold text-rose-600 sm:text-3xl">
										{formatearUSD(product.precio)}
									</p>
									<p class="text-lg text-slate-400 line-through sm:text-xl">
										{formatearUSD(product.precioAnterior)}
									</p>
								</div>
								{#if precioBolivares !== null}
									<p class="mt-1 text-lg font-semibold text-rose-600 sm:text-xl">
										{formatearVES(precioBolivares)}
									</p>
								{/if}
							</div>
							<span class="self-start rounded-full bg-rose-500 px-3 py-1.5 text-xs font-bold uppercase tracking-widest text-white shadow">
								Oferta
							</span>
						</div>
					{:else}
						<div class="rounded-4xl bg-sky-100 w-38 px-5 py-4 sm:min-w-52">
							<p class="font-Manrope text-2xl text-sky-700 sm:text-3xl">
								{formatearUSD(product.precio)}
							</p>
							{#if precioBolivares !== null}
								<p class="mt-1 text-lg font-semibold text-sky-700 sm:text-xl">
									{formatearVES(precioBolivares)}
								</p>
							{/if}
						</div>
					{/if}
				</div>

				<p
					class="mt-6 whitespace-pre-line font-Manrope text-base leading-7 text-gray-500
			sm:text-lg
			lg:text-xl lg:leading-8
			2xl:text-2xl"
				>
					{product.descripcion}
				</p>

				{#if product.ingredientes || product.modoDeUso}
					<div class="mt-6">
						<div class="flex w-fit rounded-full bg-slate-100 p-1">
							{#if product.ingredientes}
								<button
									type="button"
									onclick={() => alternarPestaña("ingredientes")}
									aria-pressed={pestañaActiva === "ingredientes"}
									class="rounded-full px-4 py-2 text-sm font-semibold transition"
									class:bg-white={pestañaActiva === "ingredientes"}
									class:text-slate-800={pestañaActiva === "ingredientes"}
									class:shadow-sm={pestañaActiva === "ingredientes"}
									class:text-slate-500={pestañaActiva !== "ingredientes"}
								>
									Ingredientes
								</button>
							{/if}

							{#if product.modoDeUso}
								<button
									type="button"
									onclick={() => alternarPestaña("modoDeUso")}
									aria-pressed={pestañaActiva === "modoDeUso"}
									class="rounded-full px-4 py-2 text-sm font-semibold transition"
									class:bg-white={pestañaActiva === "modoDeUso"}
									class:text-slate-800={pestañaActiva === "modoDeUso"}
									class:shadow-sm={pestañaActiva === "modoDeUso"}
									class:text-slate-500={pestañaActiva !== "modoDeUso"}
								>
									Modo de uso
								</button>
							{/if}
						</div>

						{#if pestañaActiva === "ingredientes"}
							<p
								class="mt-4 whitespace-pre-line font-Manrope text-sm leading-6 text-gray-500 sm:text-base"
							>
								{product.ingredientes}
							</p>
						{:else if pestañaActiva === "modoDeUso"}
							<p
								class="mt-4 whitespace-pre-line font-Manrope text-sm leading-6 text-gray-500 sm:text-base"
							>
								{product.modoDeUso}
							</p>
						{/if}
					</div>
				{/if}

				{#if agotado}
					<p
						class="mt-8 inline-flex w-fit items-center gap-2 rounded-full bg-slate-900/90 px-4 py-2 text-xs font-semibold uppercase tracking-[0.2em] text-white"
					>
						Agotado
					</p>
				{:else if product.stock === 1}
					<p class="mt-8 text-sm font-semibold text-amber-600">
						¡Última unidad disponible!
					</p>
				{/if}

				<!-- max-[22rem]: solo en celulares con la letra del sistema
				agrandada (ver layout.css) el selector y el botón se apilan. -->
				<div class="mt-8 flex gap-4 max-[22rem]:flex-col sm:flex-row sm:items-center">
					<div
						class="flex h-14 w-full items-center rounded-full
			border border-black/30 px-2 sm:w-auto"
						class:opacity-50={agotado}
					>
						<button
							type="button"
							aria-label="Disminuir cantidad"
							onclick={restar}
							disabled={agotado}
							class="px-5 text-2xl text-black/50 disabled:cursor-not-allowed"
						>
							−
						</button>

						<p class="min-w-10 text-center text-xl text-black/60">
							{cantidad}
						</p>

						<button
							type="button"
							aria-label="Aumentar cantidad"
							onclick={sumar}
							disabled={agotado || cantidad >= product.stock}
							class="px-5 text-2xl text-black/50 disabled:cursor-not-allowed disabled:opacity-40"
						>
							+
						</button>
					</div>

					<button
						type="button"
						onclick={agregarAlCarrito}
						disabled={agotado}
						class="h-14 w-full rounded-full bg-gray-600 px-8
			text-base font-semibold text-white transition
			hover:bg-gray-500 disabled:cursor-not-allowed disabled:bg-slate-300 disabled:hover:bg-slate-300 sm:flex-1 lg:text-lg"
					>
						{agotado ? 'Sin stock' : 'Agregar al carrito'}
					</button>
				</div>
				{#if mensaje}
					<div
						role="status"
						class="mt-4 rounded-2xl border border-green-200 bg-green-50 px-5 py-3 text-sm text-green-700"
					>
						{mensaje}
					</div>
				{/if}

				<div class="mt-6 border-t border-slate-100 pt-6">
					<p class="text-sm font-semibold uppercase tracking-wide text-slate-500">
						Calificar este producto
					</p>

					{#if resenaEnviada}
						<p class="mt-3 flex items-center gap-2 text-sm font-medium text-sky-700">
							<Icon icon="material-symbols:check-circle-outline-rounded" width="18" />
							¡Gracias por tu reseña!
						</p>
					{:else}
						<div class="mt-3 flex flex-wrap items-center gap-4">
							<div class="flex gap-1">
								{#each [1, 2, 3, 4, 5] as estrella}
									<button
										type="button"
										onclick={() => (calificacionSeleccionada = estrella)}
										onmouseenter={() => (calificacionHover = estrella)}
										onmouseleave={() => (calificacionHover = 0)}
										aria-label={`Calificar con ${estrella} estrella${estrella > 1 ? "s" : ""}`}
										class="p-0.5"
									>
										<Icon
											icon={(calificacionHover || calificacionSeleccionada) >=
											estrella
												? "material-symbols:star-rounded"
												: "material-symbols:star-outline-rounded"}
											width="26"
											class={(calificacionHover || calificacionSeleccionada) >=
											estrella
												? "text-amber-400"
												: "text-slate-300"}
										/>
									</button>
								{/each}
							</div>

							<button
								type="button"
								onclick={enviarResena}
								disabled={!calificacionSeleccionada || enviandoResena}
								class="rounded-full bg-slate-100 px-5 py-2 text-sm font-semibold text-slate-700 transition hover:bg-slate-200 disabled:cursor-not-allowed disabled:opacity-50"
							>
								{enviandoResena ? "Enviando..." : "Agregar reseña"}
							</button>

							<p class="text-sm text-slate-400">
								{conteoResenasMostrado} reseña{conteoResenasMostrado === 1
									? ""
									: "s"}
							</p>
						</div>

						{#if errorResena}
							<p class="mt-2 text-xs text-red-600">{errorResena}</p>
						{/if}
					{/if}
				</div>
			</div>
		</div>
	{/key}

		{#if recomendados.length > 0}
			<div
				class="mx-auto max-w-7xl px-4 pb-16 sm:px-6 md:px-8 lg:px-12 2xl:max-w-[1600px]"
			>
				<p
					class="mb-8 text-center font-Manrope text-3xl text-slate-700 sm:text-4xl"
				>
					Recomendados
				</p>

				<div
					bind:this={grillaRecomendados}
					class="flex snap-x snap-mandatory gap-3 overflow-x-auto scroll-smooth pb-2 [-webkit-overflow-scrolling:touch] sm:grid sm:snap-none sm:grid-cols-2 sm:gap-5 sm:overflow-visible sm:pb-0 xl:grid-cols-4"
				>
					{#each recomendados as producto (producto.id)}
						<div
							class="w-[calc((100%-0.75rem)/2)] shrink-0 snap-start sm:w-auto sm:shrink"
						>
							<Tarjeta
								{...producto}
								tasaBCV={data?.tasaBCV?.promedio ?? null}
								etiquetaSuperior="marca"
							/>
						</div>
					{/each}
				</div>

				<div class="mt-8 flex justify-center">
					<a
						href="/products?categoria={encodeURIComponent(
							product.Tipo,
						)}"
						class="rounded-full bg-slate-700 px-8 py-3 text-sm font-semibold uppercase tracking-[0.15em] text-white transition hover:bg-slate-600"
					>
						Ver todo
					</a>
				</div>
			</div>
		{/if}
	{:else}
		<div class="p-24 text-center">
			<p class="text-2xl text-slate-600">Producto no encontrado</p>
		</div>
	{/if}
</section>
