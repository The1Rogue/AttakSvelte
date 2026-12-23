<!-- svelte-ignore a11y_click_events_have_key_events, a11y_no_static_element_interactions, a11y_missing_attribute, a11y_no_noninteractive_element_interactions, a11y_consider_explicit_label -->
 
<script lang="ts">
	import favicon from '$lib/assets/Attak.svg';
	import '$lib/assets/global.css'

	import Chat from '$lib/chat/chatTab.svelte';
	import { toasts } from '$lib/ui/toast.svelte';
	import { theme, settings, colorString } from "$lib/theme.svelte"
	import { ACTIVE_BACKEND, connect, disconnect, games, isConnected, timeString } from "$lib/backends/connector.svelte"

	import { fade } from "svelte/transition";
	import { page } from '$app/state';
	import { goto } from '$app/navigation';
    import { addDirect } from '$lib/chat/chats.svelte';
    import Icon from '$lib/ui/icon.svelte';


	let { children } = $props();

	if ((!isConnected()) && localStorage.getItem("username") != undefined) {
		connect(localStorage.getItem("username") || "", localStorage.getItem("pass") || "")
	}

	let w = $state(1)

	function challenge(user: String) {
		let t = localStorage.getItem("seekSettings")
		
		if (t != null) {
			let t2 = JSON.parse(t)
			t2.p2 = user
			localStorage.setItem("seekSettings", JSON.stringify(t2))
		} else {
			localStorage.setItem("seekSettings", `{"p2": "${user}"}`)
		}
		goto("/newGame")
	}

	let onlineElement = $state(undefined)
	let menuElement = $state(undefined)
	
</script>

<svelte:window bind:outerWidth={w}/>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>


<div
	style:--primary={colorString(theme.ui.primary)}
	style:--secondary={colorString(theme.ui.secondary)}
	style:--ui={colorString(theme.ui.ui)}
	style:--accent={colorString(theme.ui.accent)}
	style:--panel={colorString(theme.ui.panel)}
	style:--text_light={colorString(theme.ui.text_light)}
	style:--text_dark={colorString(theme.ui.text_dark)}

	style:--notif={"#00FF3FAF"}
	style:--warn={"#CD5C5CAF"}

	style:--board_light={colorString(theme.board.light)}
	style:--board_dark={colorString(theme.board.dark)}
	style:--board_reserves={colorString(theme.board.reserves)}
	style:--board_gap={theme.board.style > 0 ? 2 * theme.board.style-1 : 0}%
	style:--board_round={theme.board.style > 0 ? 4*(theme.board.style-1) : -50/3 * theme.board.style}%
	
	style:--piece_border={theme.pieces.border_width * .5}em
	style:--white={colorString(theme.pieces.white)}
	style:--white_border={colorString(theme.pieces.white_border)}
	style:--black={colorString(theme.pieces.black)}
	style:--black_border={colorString(theme.pieces.black_border)}

	style:--ring1={theme.board.rings > 0 ? colorString(theme.board.ring1) : "#0000"}
	style:--ring2={theme.board.rings > 1 ? colorString(theme.board.ring2) : "#0000"}
	style:--ring3={theme.board.rings > 2 ? colorString(theme.board.ring3) : "#0000"}
	style:--ring4={theme.board.rings > 3 ? colorString(theme.board.ring4) : "#0000"}
	style:--ring_opacity={theme.board.rings > 0 ? theme.board.ring_opacity : 0}%

	style:--shadow={colorString(theme.pieces.shadow)}
	style:--anim_speed={settings.animation_speed}ms
	style:background=var(--secondary)
>
<header>
	<a href="/"><img src={favicon} alt="logo"/><h1>Attak</h1></a>

	{#if w > 500}
		<div style="flex-grow: 1"></div>

		<details bind:this={onlineElement} onfocusout={() => {if (!onlineElement.matches(":focus-within")) onlineElement.open = false}}>
			<summary class="headbutton"><Icon name="group"/></summary>
			<div class="float online">
				{#each ACTIVE_BACKEND.online as user}
					{#if user != ACTIVE_BACKEND.username}
						<div>
							<p>{user}</p>
							<button onclick={() => addDirect(user)}><Icon name="chat_add"/></button>
							<button onclick={() => challenge(user)}><Icon name="swords"/></button>
						</div>
					{/if}
				{/each}
			</div>
		</details>

		<a href="/history" class="headbutton" title="settings">
				<Icon name="cloud"/>
		</a>

		<a href="/settings" class="headbutton" title="settings">
				<Icon name="settings"/>
		</a>

		{#if ACTIVE_BACKEND.connected}
			<a href="/profile" style="font-size:.85em">
					{ACTIVE_BACKEND.username}
			</a>
		{/if}
	{:else}
		<details bind:this={menuElement}
			// onfocusout={() => {if (!menuElement.matches(":focus-within")) menuElement.open = false}}
			class="headbutton">
			<summary><Icon name="menu"/></summary>
			<div class="menu">
				<details>
					<summary><Icon name="group"/> Online Players</summary>
					<div class="online">
						{#each ACTIVE_BACKEND.online as user}
							{#if user != ACTIVE_BACKEND.username}
								<div>
									<p>{user}</p>
									<button onclick={() => addDirect(user)}><Icon name="chat_add"/></button>
									<button onclick={() => challenge(user)}><Icon name="swords"/></button>
								</div>
							{/if}
						{/each}
					</div>
				</details>
				<a href="/history"><Icon name="cloud"/> games database</a>
				<a href="/settings"><Icon name="settings"/> settings</a>
				{#if ACTIVE_BACKEND.connected}
					<a href="/profile"><Icon name="person"/> profile</a>
				{/if}
			</div>
		</details>
	{/if}
</header>

<div class="mainbody">
	{@render children()}
</div>

<div class="tabs">
	{#if page.url.pathname != "/game" && Object.keys(games).length > 0}
		<a class="boardpopup" href="/game">
				<Icon name="grid"/>
		</a>
	{/if}

	{#if ACTIVE_BACKEND.outgoingSeek != undefined}
	<!-- {#if true} -->
		<div class="outgoingseek" onclick={() => ACTIVE_BACKEND.removeSeek()}>
			<p>&nbsp{ACTIVE_BACKEND.outgoingSeek.p2} {ACTIVE_BACKEND.outgoingSeek.size}s +{ACTIVE_BACKEND.outgoingSeek.halfkomi / 2} komi {timeString(ACTIVE_BACKEND.outgoingSeek)}&nbsp</p>
			<Icon name="throbber"/>
		</div>
	{/if}
</div>

<Chat/>

<div class="toasts">
    {#each toasts as toast}
        <div class="toast {toast[1] ? 'error': ''}" transition:fade>
                {toast[0]}
        </div>
    {/each}
</div>
</div>


<style>

a {
	color: var(--text_light);
	text-decoration: none;
}

h1 {
	margin:0;
}

img {
	margin: 0 10px 0 0 ;
	height: 100%;
	display: inline-block;
}

header {
	position: sticky;
	top: 0;
	z-index: 100;
	display: flex;
	justify-content: space-between;
	align-items: center;
	background: var(--ui);

	height: 50px;
	width: 100%;
	padding: 0 1vw;
	box-sizing: border-box;
	gap: 1vw;
}

.headbutton {
	font-size: 1.5em;
}

header > * {
	display: flex;
	padding: 0 1vw;
	height: 100%;
	align-items: center;
	color: var(--text_light);
	background: 0;
	border: none;
}

.float {
	position: fixed;
	top: 50px;
	right: 0;
	width: 20em;
}

.online {
	background: var(--accent);
	padding: .5rem;
	border-radius: 5px;
	display: flex;
	flex-direction: column;
	gap: 2px;
	div {
		display: flex;
		background: var(--panel);
		padding: .1rem .5rem;
	}
	p {
		flex-grow: 1;
		margin: auto;
	}
	button {
		border: none;
		padding: 5px 10px;
		background: none;
		font-size: 24px;
		&:hover {
			background: var(--accent);
		}
	}
}

summary {
	list-style: none;
	text-align: center;
}

.menu {
	position: absolute;
	top: 50px;
	left: 0;
	width: 100vw;
	z-index: 101;
	display: flex;
	flex-direction: column;
	height: 100%;
	> * {
		text-align: center;
		background: var(--accent);
		color: var(--text_light);
		border: none;
		padding: .75em;
		font-size: .75em;
		:global(svg) {
			display: inline-block;
			vertical-align: middle;
			font-size: 1.25em;
		}
	}
	> *:hover {
			background: var(--ui);
	}
}

header > :not(div):hover {
	cursor: pointer;
	background: var(--accent);
}

.toasts {
	position: fixed;
	bottom: 10%;
	left: 50%;
	transform: translate(-50%, 0);
	z-index: 101;
}

.toast {
	font-size: 2em;
	margin: 5px;
	padding: 3px 10px;
	border-radius: 20px;
	background: var(--notif);
	color: var(--text_dark)
}

.error {
	background: var(--warn);
}

.mainbody {
	height: calc(100vh - 50px);
}

.tabs {
	z-index: 2;
	display: flex;
	flex-direction: column;
	position: fixed;
	left: 0;
	top: 15%;
	align-items: start;
	
}

.boardpopup {
	height: 32px;
	background: var(--primary);
	margin: 10px 0;
	padding: 3px;
	border-radius: 0 5px 5px 0;
	transition: padding var(--animSpeed);
	font-size: 2rem;
	:global(svg) {
		fill: var(--text_dark);
	}
}

.boardpopup:hover {
	background: var(--accent);
	padding-left: 10px;
	:global(svg) {
		fill: var(--text_light);
	}
}

.outgoingseek {
	background: var(--primary);
	font-size: 0;
	border-radius: 0 5px 5px 0;
	transition: padding var(--animSpeed);
	color: var(--text_dark);
	overflow: hidden;
	> p {
		font-size: 1rem;
		height: 1rem;
		padding: .5rem 0;
		transition: max-width calc(2 * var(--anim_speed));
		overflow: hidden;
		display: inline-block;
		max-width: 0;
		margin: 0;
		color: inherit;
	}
	&:hover {
		background: var(--accent);
		padding-left: 10px;
		color: var(--text_light);
		> p {
			max-width: 20rem;
		}
		:global(svg) {
			fill: var(--text_light);
		}
	}
	:global(svg) {
		fill: var(--text_dark);
		display: inline-block;
		vertical-align:top;
		padding: 3px;
		font-size: 2rem;
		animation: 2s ease-in-out 1s infinite normal none running rotate;
	}
}


@keyframes rotate {
  0% {
    transform: rotate(0);
  }
  100% {
    transform: rotate(360deg);
  }
}


</style>