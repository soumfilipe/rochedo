<script>
	import Icone from './Icone.svelte';

	/** O círculo de concluir tarefa. O rótulo diz a ação e o alvo.
	 *  <Check bind:feito rotulo="Concluir Treino na academia" />
	 *  `aoMudar(feito)` é chamado a cada toque. */
	let { feito = $bindable(false), rotulo, desabilitado = false, aoMudar } = $props();
	const alternar = () => {
		feito = !feito;
		aoMudar?.(feito);
	};
</script>

<button type="button" class="ro-check" aria-pressed={feito} aria-label={rotulo} disabled={desabilitado} onclick={alternar}>
	<Icone nome="check" tamanho={14} />
</button>
