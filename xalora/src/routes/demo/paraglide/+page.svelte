<script lang="ts">
	import { setLocale } from '$lib/paraglide/runtime';
	import { page } from '$app/state';
	import { goto } from '$app/navigation';
	import { m } from '$lib/paraglide/messages.js';
</script>

<h1>{m.hello_world({ name: 'SvelteKit User' })}</h1>
<div>
	<button onclick={() => setLocale('en-uk')}>en-uk</button>
	<button onclick={() => setLocale('en-us')}>en-us</button>
	<button onclick={() => setLocale('fr-fr')}>fr-fr</button>
	<button onclick={() => setLocale('it-it')}>it-it</button>
	<button onclick={() => setLocale('es-es')}>es-es</button>
	<button onclick={() => setLocale('pt-pt')}>pt-pt</button>
	<button onclick={() => setLocale('pt-br')}>pt-br</button>
	<button onclick={() => setLocale('de-de')}>de-de</button>
	<button onclick={() => setLocale('de-ch')}>de-ch</button>
	<button onclick={() => setLocale('nl-nl')}>nl-nl</button>
	<button onclick={() => setLocale('ne-np')}>ne-np</button>
	<button onclick={() => setLocale('as-in')}>as-in</button>
	<button onclick={() => setLocale('bn-in')}>bn-in</button>
	<button onclick={() => setLocale('gu-in')}>gu-in</button>
	<button onclick={() => setLocale('hi-in')}>hi-in</button>
	<button onclick={() => setLocale('kn-in')}>kn-in</button>
	<button onclick={() => setLocale('kok-in')}>kok-in</button>
	<button onclick={() => setLocale('ml-in')}>ml-in</button>
	<button onclick={() => setLocale('ne-in')}>ne-in</button>
	<button onclick={() => setLocale('or-in')}>or-in</button>
	<button onclick={() => setLocale('pa-in')}>pa-in</button>
	<button onclick={() => setLocale('sa-in')}>sa-in</button>
	<button onclick={() => setLocale('ta-in')}>ta-in</button>
	<button onclick={() => setLocale('te-in')}>te-in</button>
	<button onclick={() => setLocale('ur-in')}>ur-in</button>
	<button onclick={() => setLocale('ar-sa')}>ar-sa</button>
	<button onclick={() => setLocale('ar')}>ar</button>
</div>
<p>
	If you use VSCode, install the <a
		href="https://marketplace.visualstudio.com/items?itemName=inlang.vs-code-extension"
		target="_blank">Sherlock i18n extension</a
	> for a better i18n experience.
</p>
