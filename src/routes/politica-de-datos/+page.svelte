<script lang="ts">
	import { contactInfo } from '$lib/config';

	const email = contactInfo.email.address;
</script>

<svelte:head>
	<title>Política de Tratamiento de Datos Personales - HablarloSana</title>
	<meta
		name="description"
		content="Política de Tratamiento de Datos Personales de Hablarlo Sana, conforme a la Ley 1581 de 2012."
	/>
</svelte:head>

<main class="policy-page">
	<div class="container">
		<a href="/landingpage" class="back-link">← Volver al inicio</a>

		<header class="policy-header">
			<h1>Política de Tratamiento de Datos Personales</h1>
			<p class="brand">HABLARLO SANA</p>
			<dl class="details">
				<div>
					<dt>Correo</dt>
					<dd><a href="mailto:{email}">{email}</a></dd>
				</div>
				<div>
					<dt>Sitio web</dt>
					<dd><a href="https://www.hablarlosana.com">www.hablarlosana.com</a></dd>
				</div>
				<div>
					<dt>Domicilio</dt>
					<dd>Medellín, Antioquia, Colombia</dd>
				</div>
			</dl>
		</header>

		<article class="policy-body">
			<section>
				<h2><span class="num">1.</span> Nuestro compromiso con tu privacidad</h2>
				<p>
					En Hablarlo Sana protegemos tu información personal y respetamos la confidencialidad de
					los procesos psicológicos. Esta política establece cómo recopilamos, utilizamos y
					conservamos tus datos, de acuerdo con la Ley 1581 de 2012, el Decreto 1074 de 2015 y demás
					normas colombianas aplicables.
				</p>
			</section>

			<section>
				<h2><span class="num">2.</span> ¿Qué información recopilamos y para qué?</h2>
				<p>
					Según el servicio solicitado, podemos recopilar datos de identificación y contacto,
					información administrativa y datos relacionados con tu salud física, mental, antecedentes
					personales y proceso terapéutico.
				</p>
				<p>Esta información se utiliza para:</p>
				<ul>
					<li>Gestionar solicitudes, citas, comunicaciones y pagos.</li>
					<li>Realizar evaluaciones, intervenciones y seguimiento psicológico.</li>
					<li>Elaborar y custodiar historias clínicas.</li>
					<li>Cumplir obligaciones legales y profesionales.</li>
				</ul>
				<p>
					Los datos sensibles, como la información de salud, reciben especial protección. Su
					suministro y autorización son facultativos, salvo las excepciones legales. Cuando sean
					indispensables para la atención, se explicarán las posibles limitaciones de no
					proporcionarlos.
				</p>
				<p>
					Las comunicaciones publicitarias requerirán la autorización correspondiente cuando sea
					exigible.
				</p>
			</section>

			<section>
				<h2><span class="num">3.</span> Confidencialidad y protección de datos</h2>
				<p>
					La información compartida durante la atención psicológica está protegida por el secreto
					profesional. Solo podrá comunicarse a terceros con autorización o en los casos permitidos
					o exigidos por la ley, incluyendo situaciones que requieran medidas de protección.
				</p>
				<p>
					Se aplicarán medidas razonables de seguridad y acceso restringido. Las historias clínicas
					y demás registros se conservarán durante los plazos legalmente establecidos.
				</p>
				<p>
					Cuando se utilicen plataformas tecnológicas para citas, comunicaciones o atención virtual,
					se procurará que su tratamiento de información cumpla las obligaciones de privacidad
					correspondientes.
				</p>
			</section>

			<section>
				<h2><span class="num">4.</span> Información de niños, niñas y adolescentes</h2>
				<p>
					El tratamiento de datos de menores de edad respetará su interés superior, intimidad y
					desarrollo progresivo, contando con la autorización de sus representantes legales cuando
					corresponda y escuchando al menor según su edad y madurez.
				</p>
				<p>
					Su información clínica estará sujeta a las mismas garantías de confidencialidad y a las
					protecciones especiales establecidas por la ley.
				</p>
			</section>

			<section>
				<h2><span class="num">5.</span> Tus derechos y cómo ejercerlos</h2>
				<p>
					Tienes derecho a conocer, consultar, actualizar y rectificar tus datos personales,
					solicitar información sobre su uso, acceder a ellos y solicitar su supresión o revocar
					autorizaciones cuando legalmente proceda. También puedes solicitar prueba de la
					autorización otorgada y presentar quejas ante la Superintendencia de Industria y Comercio,
					conforme a la ley.
				</p>
				<p>
					Para ejercer tus derechos, puedes escribir a <a href="mailto:{email}">{email}</a>,
					indicando tu solicitud y los datos necesarios para verificar tu identidad.
				</p>
				<p>
					Las consultas se atenderán dentro de los diez (10) días hábiles y los reclamos dentro de
					los quince (15) días hábiles, con las ampliaciones legalmente permitidas.
				</p>
			</section>

			<section>
				<h2><span class="num">6.</span> Información recopilada en nuestra página web</h2>
				<p>
					Los datos proporcionados mediante formularios, correo electrónico u otros canales del
					sitio web se utilizarán para responder solicitudes y gestionar los servicios requeridos.
				</p>
				<p>
					Si se emplean cookies, herramientas de análisis u otros servicios tecnológicos que
					recopilen datos personales, se informará sobre su uso conforme a la normativa aplicable.
				</p>
			</section>

			<section>
				<h2><span class="num">7.</span> Vigencia y actualizaciones</h2>
				<p>
					Esta política podrá actualizarse por cambios normativos o en los servicios ofrecidos. Su
					versión vigente estará disponible en
					<a href="https://www.hablarlosana.com">www.hablarlosana.com</a>.
				</p>
			</section>

			<p class="effective-date">
				Fecha de entrada en vigencia: <strong>19 de noviembre del 2026</strong>
			</p>
		</article>
	</div>
</main>

<style>
	.policy-page {
		padding: 40px 20px 64px;
		min-height: 100vh;
	}

	.container {
		max-width: 720px;
		margin: 0 auto;
		padding: 0;
	}

	.back-link {
		display: inline-block;
		margin-bottom: 2rem;
		color: var(--color-text-muted);
	}

	.back-link:hover {
		text-decoration: underline;
	}

	.policy-header {
		margin-bottom: 2rem;
		animation: fadeInDown 0.6s ease-out;
	}

	h1 {
		font-size: clamp(1.6rem, 5vw, 2.2rem);
		line-height: 1.25;
		margin-bottom: 0.5rem;
	}

	.brand {
		margin: 0 0 1.25rem;
		font-weight: 600;
		letter-spacing: 0.12em;
		color: var(--color-secondary);
	}

	.details {
		display: flex;
		flex-wrap: wrap;
		gap: 12px 28px;
		margin: 0;
		font-size: 0.95rem;
	}

	.details dt {
		font-size: 0.75rem;
		text-transform: uppercase;
		letter-spacing: 0.08em;
		color: var(--color-text-muted);
	}

	.details dd {
		margin: 2px 0 0;
		color: var(--color-text);
	}

	.policy-body {
		display: flex;
		flex-direction: column;
		gap: 1rem;
		animation: fadeInUp 0.6s ease-out 0.1s both;
	}

	section {
		position: relative;
		padding: 1.5rem 1.5rem 1.25rem;
		background: rgba(255, 255, 255, 0.9);
		border-radius: 12px;
		box-shadow: 0 4px 6px rgba(0, 0, 0, 0.05);
		overflow: hidden;
	}

	h2 {
		font-size: 1.15rem;
		line-height: 1.35;
		margin-bottom: 0.75rem;
	}

	.num {
		color: var(--color-secondary);
		margin-right: 0.25rem;
	}

	p,
	li {
		color: var(--color-text);
		line-height: 1.65;
	}

	p {
		margin: 0 0 0.75rem;
	}

	section p:last-child {
		margin-bottom: 0;
	}

	ul {
		margin: 0 0 0.75rem;
		padding-left: 1.25rem;
	}

	li {
		margin-bottom: 0.35rem;
	}

	li::marker {
		color: var(--color-primary);
	}

	.policy-body a {
		color: var(--color-primary);
		text-decoration: underline;
		text-underline-offset: 2px;
		overflow-wrap: anywhere;
	}

	.details a {
		color: var(--color-primary);
		overflow-wrap: anywhere;
	}

	.effective-date {
		margin-top: 0.5rem;
		text-align: center;
		color: var(--color-text-muted);
		font-size: 0.95rem;
	}

	@keyframes fadeInDown {
		from {
			opacity: 0;
			transform: translateY(-12px);
		}
		to {
			opacity: 1;
			transform: translateY(0);
		}
	}

	@keyframes fadeInUp {
		from {
			opacity: 0;
			transform: translateY(12px);
		}
		to {
			opacity: 1;
			transform: translateY(0);
		}
	}

	@media (prefers-reduced-motion: reduce) {
		.policy-header,
		.policy-body {
			animation: none;
		}
	}
</style>
