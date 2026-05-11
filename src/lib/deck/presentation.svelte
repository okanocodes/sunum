<script lang="ts">
	import Box from '$lib/Box.svelte';
	import Prompt from '$lib/Prompt.svelte';
	import Slide from './slide.svelte';

	let userJourney = $state(`Bir senior UX designer ve product architect gibi davran.
<br />
<br />“Sağlık & Terapi Takip Platformu” için sadece USER JOURNEY (kullanıcı yolculuğu) oluştur.
<br />
<br />Amaç:
<br />Kullanıcının uygulamayı neden kullandığını, nasıl başladığını, hangi adımlardan geçtiğini ve hedefe nasıl ulaştığını gerçek hayattaki davranışlarıyla birlikte açıklamak.
<br />
<br />Dahil et:
<br />- İlk kez uygulamayı açan kullanıcı deneyimi
<br />- Uygulamayı kullanma motivasyonu (neden kullanıyor?)
<br />- Günlük kullanım alışkanlıkları
<br />- Terapist bulma ve randevu alma süreci (gerçek yaşam senaryosu gibi)
<br />- Mood tracking (duygu takibi) kullanımı
<br />- Günlük not yazma davranışı
<br />- Bildirimlere verilen tepkiler
<br />- Uzun vadeli kullanım (retention davranışı)
<br />
<br />Ayrıca:
<br />- Kullanıcının her adımda ne düşündüğünü ve ne hissettiğini belirt
<br />- Kritik karar noktalarını açıkla (örneğin: terapist seçme, randevu alma)
<br />- UX açısından kullanıcıyı uygulamada tutan motivasyonları yaz
<br />- Modern sağlık/mental wellness uygulamaları mantığında yaz
<br />
<br />Çıktı:
<br />- Senaryo bazlı (story gibi)
<br />- Madde madde
<br />- Kısa, net ve profesyonel
<br />- Gerçek kullanıcı davranışı gibi yazılmış`);

	let designPrompt = $state(
		`Role: Sen kıdemli bir UI/UX Designer ve Product Architect'sin. Bir "Sağlık & Terapi Takip Platformu" tasarlıyorsun. Renk Paleti: Ana renk olarak Adaçayı Yeşili (#87A96B) ve Yumuşak Mavi (#4A90E2) kullan. Arka planlar için Kirli Beyaz (#F9F9F9) tercih et. Vurgu rengi (accent) olarak yumuşak Lavanta tonlarını kullan.Tipografi: Başlıklarda modern ve okunaklı 'Plus Jakarta Sans', gövde metinlerinde ise arkadaş canlısı bir his uyandıran 'Readex Pro' fontlarını kullan. Arayüz temiz, minimalist ve bol beyaz alanlı (white space) olmalı. Bunun nezninde DESIGN.MD dosyası oluştur.`
	);

	let WireframeListPrompt = $state(
		` Sen bir UX Designer'sın ve ekibinle birlikte bir sağlık & terapi takip platformu geliştiriyorsunuz. Platfor bir web app formatında olacak. Senin görevin wireframe/ekran listesini oluşturmak. Sana sağladığım kullanıcı senaryolarını da kullanarak listeyi oluştur ve bana bir md dosyası şeklinde ilet lütfen.`
	);

	let componentSystemPrompot = $state(
		`Ben bir UI Developerım. Ekibimle beraber yaptığım sağlık ve terapi takip platformu projesinde component sistemi önerilerine ihtiyacım var. Sen çok deneyimli bir UI Engineer olarak, eklediğim DESIGN.md ve WIREFRAME_SCREENLIST.md dosyalarına uyarak bana component sistemi önerileri oluşturur musun? Ve bana bir md dosyası şeklinde ilet lütfen.`
	);
</script>

<Slide animate>
	<div class="flex items-center">
		<img src="/welcome.gif" alt="Hoşgeldin" class="h-auto w-72" />
		<h1 class="capitalize!">Sunumuma Hoşgeldiniz!</h1>
	</div>
</Slide>
<Slide animate>
	<div class="grid! grid-cols-2! items-center!">
		<div class="text-left">
			<h2 class="capitalize!">Bu Sunumda</h2>
		</div>
	</div>
</Slide>

<Slide animate backgroundColor="aquamarine">
	<div class="grid! grid-cols-2! items-center! gap-6!">
		<div data-auto-animate-delay="0.6">
			<img src="/app-portrait.png" alt="Uygulama" class="float-right! h-full w-64" />
		</div>

		<div class="text-left">
			<h2 class="capitalize!">Bu Sunumda</h2>
			<div data-auto-animate-delay="0.95">
				<p>sağlık ve terapi takip uygulamamız</p>
				<p><strong><em>Sessiz Yardımcı</em></strong>yı</p>
			</div>
			<p data-auto-animate-delay="1.4">nasıl yaptığımızdan bahsedeceğim.</p>
		</div>
	</div>
</Slide>

<Slide animate backgroundColor="hsl(92.9, 26.5%, 54.12%)">
	<h3>Görevler</h3>
	<ul>
		<li>Kullanıcı Yolculuğu ve Tam Ekran Akışı</li>
		<li>Wireframe ve Ekran Listesi</li>
		<li>Renk Paleti ve Tipografi</li>
		<li>Component Sistemi Önerileri</li>
		<li>Case Study Yapısı</li>
	</ul>
</Slide>

<Slide animate backgroundColor="hsl(92.9, 26.5%, 54.12%)">
	<h3>Görevler</h3>
	<ul>
		<li data-id="target-bullet" class="text-red-500!">Kullanıcı Yolculuğu ve Tam Ekran Akışı</li>
		<li>Wireframe ve Ekran Listesi</li>
		<li>Renk Paleti ve Tipografi</li>
		<li>Component Sistemi Önerileri</li>
		<li>Case Study Yapısı</li>
	</ul>
</Slide>
<Slide animate backgroundColor="yellow">
	<h3>Görevler</h3>
	<ul>
		<li data-id="target-bullet">Kullanıcı Yolculuğu</li>
		<li>Wireframe ve Ekran Listesi</li>
		<li>Renk Paleti ve Tipografi</li>
		<li>Component Sistemi Önerileri</li>
		<li>Case Study Yapısı</li>
	</ul>
</Slide>
<Slide animate backgroundColor="yellow">
	<h3>Görevler</h3>
	<ul>
		<li>Kullanıcı Yolculuğu</li>
		<li>Tam Ekran Akışı</li>
		<li>Wireframe ve Ekran Listesi</li>
		<li>Renk Paleti ve Tipografi</li>
		<li>Component Sistemi Önerileri</li>
		<li>Case Study Yapısı</li>
	</ul>
</Slide>
<Slide animate backgroundColor="white">
	<h1 class="capitalize!">İş akışı</h1>
</Slide>

<Slide animate backgroundColor="white">
	<Slide animate backgroundColor="white">
		<figure class="flex flex-col items-center justify-center">
			<img src="/flowchart.png" alt="Elephant at sunset" style="max-width: auto;height: 90vh;" />
			<figcaption class="text-sm text-gray-500">
				Kaynak: <a
					href="https://whimsical.com/okan12/is-ak-s-3pvJG3xHZ9KoRd29VeoXGJ"
					data-preview-link>https://whimsical.com/okan12/is-ak-s-3pvJG3xHZ9KoRd29VeoXGJ</a
				>
			</figcaption>
		</figure>
	</Slide>
	<section data-background-color="hsl(205.71, 30.43%, 95.49%)">
		<div class="flex! items-center! justify-center!"></div>
		<iframe
			style="border:none"
			width="1000"
			height="650"
			src="https://whimsical.com/embed/3pvJG3xHZ9KoRd29VeoXGJ"
			title="İş Akışı Embed"
		></iframe>
	</section>
</Slide>

<Slide
	animate
	// @ts-ignore
	data-background-image="/gits.gif"
	data-background-size="400px"
	data-background-repeat="repeat"
	data-background-opacity="0.3"
>
	<h2>Prompting</h2>
	<div class="flex items-center justify-center gap-5">
		<Box data-id="box1" />
		<Box data-id="box2" />
		<Box data-id="box3" />
		<Box data-id="box4" />
		<Box data-id="box5" />
	</div>
</Slide>

<Slide
	animate
	// @ts-ignore
	data-background-image="/gits.gif"
	data-background-size="400px"
	data-background-repeat="repeat"
	data-background-opacity="0.2"
	data-auto-animate-easing="cubic-bezier(0.770, 0.000, 0.175, 1.000)"
>
	<div class="flex items-center justify-center gap-5 uppercase!">
		<div data-id="box1" data-auto-animate-delay="0" class="rounded-md! bg-blue-400! px-6! py-4!">
			<span>Rol</span>
		</div>
		<div data-id="box2" data-auto-animate-delay="0.2" class="rounded-md! bg-red-400! px-6! py-4!">
			<span>Bağlam</span>
		</div>
		<div data-id="box3" data-auto-animate-delay="0.4" class="rounded-md! bg-lime-400! px-6! py-4!">
			<span>Görev</span>
		</div>
		<div
			data-id="box4"
			data-auto-animate-delay="0.6"
			class="rounded-md! bg-fuchsia-400! px-6! py-4!"
		>
			<span>Format</span>
		</div>
		<div data-id="box5" data-auto-animate-delay="0.8" class="rounded-md! bg-amber-400! px-6! py-4!">
			<span>Kısıt</span>
		</div>
	</div>
	<div class="flex items-baseline justify-center">
		<h3 class="mt-10! text-4xl! text-yellow-300!">"Altın Formül"</h3>
		<p class="text-sm! text-gray-300!">- prompt-muhendisligi.html</p>
	</div>
	<h2>Prompting</h2>
</Slide>

<Slide backgroundColor="hsl(0, 0%, 97.65%)" animate>
	<div class="flex min-h-dvh w-full gap-10 py-2">
		<div class="grid grid-rows-2 justify-between text-left!">
			<div class="">
				<h5 class="capitalize!">Kullanıcı Yolculuğu</h5>
			</div>
			<div class="content-end">
				<Prompt></Prompt>
			</div>
		</div>
		<div></div>
	</div>
</Slide>

<Slide backgroundColor="hsl(0, 0%, 97.65%)" animate>
	<div class="grid! min-h-dvh w-full gap-10 py-2">
		<div class="flex! flex-col! justify-between! text-left!">
			<div class="">
				<h5 class="capitalize!">Kullanıcı Yolculuğu</h5>
				<div class="flex! items-baseline! gap-5">
					<h3 data-id="typing" class="text-xl! text-gray-500! normal-case! italic!">
						Aygen Yıldırım is typing
					</h3>
					<div class="dot-falling"></div>
				</div>
			</div>
			<div class="content-end">
				<Prompt prompt={userJourney}></Prompt>
			</div>
		</div>
		<div></div>
	</div>
</Slide>

<Slide backgroundColor="hsl(0, 0%, 97.65%)" animate>
	<div class="grid! min-h-dvh w-full grid-cols-12! gap-10 py-2">
		<div
			style="grid-column: 1 / -1 !important;grid-row: 1;"
			class="flex! flex-col! justify-between! text-left!"
		>
			<div class="">
				<h5 class="capitalize!">Kullanıcı Yolculuğu</h5>
				<h3 data-id="typing" class="text-xl! text-gray-500! normal-case! italic!">
					Aygen Yıldırım
				</h3>
			</div>
			<div class="content-end">
				<Prompt prompt={userJourney}></Prompt>
			</div>
		</div>
		<div style="grid-column: 7 / -1 !important;grid-row: 1; z-index: 2">
			<div class="rounded-lg! border! border-gray-300! bg-[#F9F9F9]! px-2! py-2! shadow-lg!">
				<ul class="text-lg!">
					<li>Farkındalık & İlk İhtiyaç Anı</li>

					<li>İlk Kez Uygulamayı Açma (Onboarding)</li>

					<li>Günlük Kullanım Alışkanlığı Başlangıcı</li>
					<li>Terapist Arama Süreci</li>
					<li>Randevu Alma Deneyimi</li>
					<li>Seans Sonrası Davranış</li>
					<li>Günlük Not Yazma Alışkanlığı</li>
					<li>Uzun Vadeli Kullanım (Retention)</li>
					<li>Başarılı User Journey Sonucu</li>
				</ul>
			</div>
		</div>
	</div>
</Slide>

<Slide backgroundColor="DarkTurquoise" animate restart>
	<div class="flex! min-h-dvh w-full justify-end! gap-10 py-2">
		<div class="flex! flex-col! justify-between! text-right!">
			<div class="">
				<div class="capitalize!">Renk Paleti ve Tipografi</div>
			</div>
			<div>
				<div></div>
			</div>
			<div class="content-end">
				<Prompt></Prompt>
			</div>
		</div>
	</div>
</Slide>

<Slide backgroundColor="DarkTurquoise" animate>
	<div class="flex! min-h-dvh w-full justify-end! gap-10 py-2">
		<div class="flex! flex-col! justify-between! text-right!">
			<div class="">
				<h5 class="text-right! capitalize!">Renk Paleti ve Tipografi</h5>

				<div class="flex! items-baseline! justify-end! gap-5 text-right!">
					<div class="text-xl! text-gray-500! normal-case! italic!" data-id="typing-2">
						Berivan Alpagu is typing
					</div>
					<div class="dot-falling"></div>
				</div>
			</div>
			<div>
				<div></div>
			</div>
			<div class="flex content-end justify-end text-left!">
				<Prompt prompt={designPrompt} textColor="black" fontSize="26"></Prompt>
			</div>
		</div>
	</div>
</Slide>

<Slide backgroundColor="DarkTurquoise" animate>
	<div class="flex! min-h-dvh w-full justify-end! gap-10 py-2">
		<div class="flex! flex-col! justify-between! gap-5 text-right!">
			<div class="float-right!">
				<div class="text-right! capitalize!">Renk Paleti ve Tipografi</div>
				<div class="text-xl! text-gray-500! normal-case! italic!" data-id="typing-2">
					Berivan Alpagu
				</div>
			</div>

			<div class="flex items-center justify-between">
				<!-- <div>Left Element</div> -->
				<div>
					<div class="w-fit rounded-lg! border! border-black! bg-yellow-300 px-5! py-2! shadow-lg!">
						<ol class="text-lg!">
							<li>Ürün Vizyonu</li>
							<li>Brand Personality</li>
							<li>Renk Sistemi</li>
							<li>Tipografi Sistemi</li>
							<li>Layout Sistemi</li>
							<li>UI Component Language</li>
							<li>UX Principles</li>
							<li>Motion Design</li>
							<li>Dashboard Experience</li>
							<li>Terapi Journey Screens</li>
							<li>Therapist Panel</li>
							<li>Data Visualization</li>
							<li>Empty States</li>
							<li>Notification Design</li>
							<li>Security & Trust Visuals</li>
							<li>Responsive Strategy</li>
							<li>Design Tokens</li>
							<li>Suggested Product Modules</li>
							<li>Recommended Illustration Style</li>
							<li>Final Design Principles</li>
						</ol>
					</div>
				</div>
				<div
					class="text-md! justify-end rounded-2xl! border! border-black! bg-yellow-300 pt-36 pr-5 pb-5 pl-24"
				>
					<div>DESIGN.md</div>
				</div>
			</div>
			<div class="flex content-end justify-end text-left!">
				<Prompt prompt={designPrompt}></Prompt>
			</div>
		</div>
	</div>
</Slide>

<Slide backgroundColor="DeepPink" animate restart>
	<div class="flex! min-h-dvh w-full justify-center! gap-10 py-2">
		<div class="flex! flex-col! justify-between!">
			<div class="">
				<div class="capitalize!">Wireframe ve Ekran Listesi</div>
			</div>
			<div>
				<div></div>
			</div>
			<div class="content-end">
				<Prompt fontSize="22" textColor="white"></Prompt>
			</div>
		</div>
	</div>
</Slide>
<Slide backgroundColor="DeepPink" animate>
	<div class="flex! min-h-dvh w-full justify-center! gap-10 py-2">
		<div class="flex! flex-col! justify-between!">
			<div>
				<div class="capitalize!">Wireframe ve Ekran Listesi</div>
				<div class="fragment fade-out flex! items-baseline! justify-center! gap-5">
					<div class="text-xl! text-gray-200! normal-case! italic!" data-id="typing-2">
						Sinem Doğan is typing
					</div>
					<div class="dot-falling"></div>
				</div>
				<div
					class="fragment fade-in text-xl! text-gray-200! normal-case! italic!"
					data-auto-animate-delay="1.5"
					data-id="typing-2"
				>
					Sinem Doğan
				</div>
			</div>
			<div class="fragment fade-up flex items-baseline justify-between">
				<div class="rounded-lg! border! border-black! bg-amber-600 px-5! py-2! shadow-lg!">
					<ol class="text-lg!">
						<li>Onboarding & Karşılama Grubu</li>
						<li>Günlük Takip & Mood Tracking (Daily Check-in)</li>
						<li>Terapist Keşif & Randevu Grubu</li>
						<li>Analiz & İlerleme Takibi (Retention)</li>
						<li>Destek & Ayarlar</li>
					</ol>
				</div>
				<div>
					<div
						class="justify-end! rounded-2xl! border! border-black! bg-amber-600 pt-20! pr-5! pb-5! pl-16! text-sm! font-bold!"
					>
						<div>WIREFRAME_SCREENLIST.md</div>
					</div>
				</div>
			</div>
			<div class="content-end">
				<Prompt prompt={WireframeListPrompt} fontSize="22" textColor="white"></Prompt>
			</div>
		</div>
	</div>
</Slide>

<Slide backgroundColor="MidnightBlue" animate restart>
	<div class="flex! min-h-dvh w-full justify-center! gap-10 py-2">
		<div class="flex! flex-col! justify-between!">
			<div>
				<div class="capitalize!">Component Sistemi Önerileri</div>
				<div class=" flex! items-baseline! justify-center! gap-5">
					<h4 class="text-xl! text-gray-200! normal-case! italic!" data-id="typing-aysegul">
						Ayşegül Yıldırım is typing
					</h4>
					<div class="dot-falling"></div>
				</div>
			</div>
			<div>
				<div></div>
			</div>
			<div class="content-end">
				<Prompt prompt={componentSystemPrompot} fontSize="22" textColor="white"></Prompt>
			</div>
		</div>
	</div>
</Slide>

<Slide backgroundColor="MidnightBlue" animate>
	<div class="flex! min-h-dvh w-full justify-center! gap-10 py-2">
		<div class="flex! flex-col! justify-between!">
			<div class="">
				<div class="capitalize!">Component Sistemi Önerileri</div>
				<div class="fragment fade-out flex! items-baseline! justify-center! gap-5">
					<h4 class="text-xl! text-gray-200! normal-case! italic!" data-id="typing-aysegul">
						Ayşegül Yıldırım is typing
					</h4>
					<div class="dot-falling"></div>
				</div>
				<h4 class="fragment fade-in text-xl! text-gray-200! normal-case! italic!">
					Ayşegül Yıldırım
				</h4>
			</div>
			<div class="mb-8 flex items-baseline justify-between">
				<div
					class="fragment fade-up rounded-lg! border! border-black! bg-indigo-600 px-5! py-2! shadow-lg!"
				>
					<ol class="text-lg!">
						<li>Tech Stack Önerisi</li>
						<li>Monorepo & Package Yapısı</li>
						<li>Design Token Implementation</li>
						<li>Component Architecture</li>
						<li>Component Catalog (Engineering Detail)</li>
						<li>Component–Ekran Eşleştirme</li>
						<li>State Management Stratejisi</li>
						<li>Animation & Motion</li>
						<li>Accessibility (A11y) Standardı</li>
						<li>Testing Stratejisi</li>
						<li>Performance Bütçesi</li>
						<li>Internationalization (i18n)</li>
						<li>Dark Mode</li>
						<li>Component PR Şablonu</li>
						<li>Naming Conventions</li>
						<li>Geliştirme Roadmap'i</li>
						<li>Tooling & DX</li>
						<li>Documentation</li>
						<li>Security Notları (Sağlık Verisi)</li>
					</ol>
				</div>
				<div>
					<div
						class="fragment fade-up justify-end! rounded-2xl! border! border-black! bg-indigo-600 pt-20! pr-5! pb-5! pl-16! text-sm! font-bold!"
					>
						<div>COMPONENT_SYSTEM.md</div>
					</div>
				</div>
			</div>
			<div class="content-end">
				<Prompt prompt={componentSystemPrompot} fontSize="22" textColor="white"></Prompt>
			</div>
		</div>
	</div>
</Slide>

<Slide backgroundColor="white" animate restart>
	<div class="min-h-dvh w-full justify-center!">
		<div>Tam Ekran Akışı</div>
		<ul class="grid-container m-auto grid! py-2">
			<li class="fragment"><img src="/figma/01.jpg" width="150px" alt="1" /></li>
			<li class="fragment"><img src="/figma/02.jpg" width="150px" alt="2" /></li>
			<li class="fragment"><img src="/figma/03.jpg" width="150px" alt="3" /></li>
			<li class="fragment"><img src="/figma/04.jpg" width="150px" alt="4" /></li>
			<li class="fragment"><img src="/figma/05.jpg" width="150px" alt="5" /></li>
			<li class="fragment z-10"><img src="/figma/06.jpg" width="150px" alt="6" /></li>
			<li class="fragment"><img src="/figma/07.jpg" width="150px" alt="7" /></li>
		</ul>
		<!-- <img src="/figma/01.jpg" width="150px" alt="1" />

		<img src="/figma/02.jpg" width="150px" alt="2" /> -->
	</div>
</Slide>
<Slide
	//@ts-ignore
	data-background-iframe="/CASE_STUDY.html"
	restart
>
	<h3>Case Tudy</h3>
	<ul class="! list-none! rounded-md! bg-gray-500/25! p-5!">
		<li>Proje Genel Bakışı</li>
		<li>Problem Tanımı ve Pazar İhtiyacı</li>
		<li>Stratejik Planlama ve Metodoloji</li>
		<li>Tasarım Dili ve Kullanıcı Deneyimi (UX)</li>
		<li>Uygulama ve İcra Süreci (Kritik Modüller)</li>
		<li>Güvenlik, Gizlilik ve Yasal Uyumluluk</li>
		<li>Ölçülebilir Başarı ve Sonuçlar (KPIs)</li>
		<li>Çıkarılan Dersler (Retrospective)</li>
	</ul>
</Slide>

<Slide restart>
	<div class="flex items-center gap-10">
		<img src="/bye.gif" alt="Hoşgeldin" class="h-auto w-72" />
		<div class="text-left!">
			<div class=" text-5xl!">Dinlediğiniz için ekibim adına teşekkür ederim.</div>
			<p>Görüşmek üzere.</p>
		</div>
	</div>
</Slide>

<style>
	.grid-container {
		grid-template-columns: 4fr 2fr 2fr 3fr 6fr;
	}
	.grid-container li {
		list-style: none !important;
	}
	.grid-container li img {
		display: block;
		width: 100%;
		border-radius: 15px;
		border: 1px solid black;
	}

	.grid-container li:nth-child(1) {
		grid-row: 1 / span 2;
		grid-column: 1 / span 2;
		z-index: 2;
	}

	.grid-container li:nth-child(2) {
		grid-row: 2 / span 4;
		grid-column: 2 / span 3;
	}
	.grid-container li:nth-child(3) {
		grid-row: 4 / span 3;
		grid-column: 4 / span 2;
		z-index: 2;
	}
	.grid-container li:nth-child(4) {
		grid-row: 1 / span 3;
		grid-column: 5 / span 2;
	}
	.grid-container li:nth-child(6) {
		grid-row: 2 / span 2;
		grid-column: 3 / span 2;
	}

	.grid-container li:nth-child(7) {
		grid-row: 1 / span 1;
		grid-column: 4 / span 1;
	}

	.grid-container li:nth-child(8) {
		grid-row: 3 / span 2;
		grid-column: 1 / span 2;
	}
</style>
