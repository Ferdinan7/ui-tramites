<!-- src/routes/+page.svelte -->
<script lang="ts">
  import { onMount } from "svelte";
  import TramiteCard from "$lib/components/TramiteCard.svelte";
  import { getTramites } from "$lib/api/api"; // función que hace la query al backend

  let tramitesGrouped: { category: string; tramites: any[] }[] = [];
  let loading = true;
  let error: string | null = null;

  onMount(async () => {
    try {
      tramitesGrouped = await getTramites();
    } catch (err: any) {
      error = err.message;
      console.error(err);
    } finally {
      loading = false;
    }
  });
</script>

<div class="flex min-h-screen bg-gray-100">
  <!-- Sidebar -->
  <aside class="w-64 bg-white shadow-lg p-6">
    <h2 class="text-2xl font-bold mb-6">Menú</h2>
    <nav class="space-y-4">
      <a href="#" class="block text-gray-700 hover:text-green-600">Trámites</a>
      <a href="#" class="block text-gray-700 hover:text-green-600">Perfil</a>
      <a href="#" class="block text-gray-700 hover:text-green-600">Notificaciones</a>
    </nav>
  </aside>

  <!-- Main content -->
  <div class="flex-1 flex flex-col">
    <!-- Topbar -->
    <header class="bg-white shadow p-4 flex justify-end items-center">
      <span class="flex items-center gap-2 text-gray-700">
        <svg
          xmlns="http://www.w3.org/2000/svg"
          class="h-6 w-6 text-gray-500"
          fill="none"
          viewBox="0 0 24 24"
          stroke="currentColor"
        >
          <path
            stroke-linecap="round"
            stroke-linejoin="round"
            stroke-width="2"
            d="M5.121 17.804A9 9 0 1119 12v1.5M15 21H9m6-4H9m12-4h-4a4 4 0 00-8 0H5a7 7 0 0114 0z"
          />
        </svg>
        <span>Juan Pérez</span>
      </span>
    </header>

    <!-- Content -->
    <main class="flex-1 p-8 overflow-y-auto">
      <h1 class="text-3xl font-bold mb-8 text-gray-800">Catálogo de Trámites</h1>

      {#if loading}
        <p class="text-gray-500">Cargando trámites...</p>
      {:else if error}
        <p class="text-red-500">{error}</p>
      {:else}
        {#each tramitesGrouped as group}
          <section class="mb-12">
            <h2 class="text-2xl font-semibold text-green-600 mb-6">{group.category}</h2>
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
              {#each group.tramites as tramite}
                <TramiteCard {...tramite} />
              {/each}
            </div>
          </section>
        {/each}
      {/if}
    </main>
  </div>
</div>
