<script>
    import AccountMenu from "$lib/AccountMenu.svelte";
  import AccountMenuButton from "$lib/AccountMenuButton.svelte";
  import BiohazardDialog from "$lib/BiohazardDialog.svelte";
  import HomeSearch from "$lib/HomeSearch.svelte";
  import LikeStatsView from "$lib/LikeStatsView.svelte";
  import LoginDialog from "$lib/LoginDialog.svelte";
</script>

<h1>Welcome to SvelteKit</h1>
<p>Visit <a href="https://svelte.dev/docs/kit">svelte.dev/docs/kit</a> to read the documentation</p>
<AccountMenu/>
<HomeSearch />
<LoginDialog onClose={() => {}} />
<BiohazardDialog onClose={() => {}} onConfirm={() => {}} />
<LikeStatsView />