# MyPlants
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="apple-mobile-web-app-title" content="Meu Jardim" />
  <title>Meu Jardim — Controle Botânico</title>

  <!-- Google Fonts: Plus Jakarta Sans & Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=Plus+Jakarta+Sans:wght@500;600;700&display=swap" rel="stylesheet">

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Lucide Icons -->
  <script src="https://unpkg.com/lucide@latest"></script>

  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            cream: {
              50: '#F9F8F5',
              100: '#F2F0EA',
              200: '#E5E2D9',
            },
            moss: {
              900: '#182B20',
              800: '#243D2E',
              700: '#31523E',
            },
            sage: {
              50: '#F2F6F3',
              100: '#E4ECE6',
              500: '#557A64',
              600: '#426652',
            },
            terracotta: {
              100: '#F9EBE6',
              500: '#C2593F',
              600: '#A6462F',
            }
          },
          fontFamily: {
            display: ['"Plus Jakarta Sans"', 'sans-serif'],
            sans: ['"Inter"', 'sans-serif'],
          }
        }
      }
    }
  </script>

  <style>
    body {
      background-color: #F9F8F5;
      color: #1E2421;
      -webkit-font-smoothing: antialiased;
    }

    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(6px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .animate-fade-in {
      animation: fadeIn 0.25s cubic-bezier(0.16, 1, 0.3, 1) forwards;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col font-sans selection:bg-sage-100 selection:text-moss-900">

  <!-- Toast de Feedback -->
  <div id="toast-container" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 pointer-events-none"></div>

  <!-- Input Oculto para Galeria Rápida do Card -->
  <input type="file" id="quick-card-photo-input" accept="image/jpeg,image/png,image/webp,image/heic,image/heif,image/*" class="hidden" />

  <!-- =====================================================================
       CABEÇALHO LIMPO E EXECUTIVO
  ====================================================================== -->
  <header class="sticky top-0 z-30 bg-cream-50/95 backdrop-blur-md border-b border-cream-200">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between gap-3">
      <!-- Marca (Botão de Retorno à Página Principal) -->
      <button
        type="button"
        onclick="goToHome()"
        title="Voltar para a página principal"
        class="flex items-center gap-2.5 min-w-0 text-left group cursor-pointer focus:outline-none"
      >
        <div class="w-8 h-8 rounded-[3px] bg-moss-900 group-hover:bg-moss-800 flex items-center justify-center text-cream-50 shrink-0 transition-colors">
          <i data-lucide="sprout" class="w-4 h-4"></i>
        </div>
        <div class="min-w-0">
          <h1 class="font-display text-base sm:text-lg font-bold tracking-tight text-moss-900 group-hover:text-sage-600 leading-none truncate transition-colors">
            Meu Jardim
          </h1>
          <p class="text-[11px] text-stone-400 mt-0.5 hidden sm:block">Coleção &amp; Cuidados</p>
        </div>
      </button>

      <!-- Ações Principais -->
      <div class="flex items-center gap-2 shrink-0">
        <div class="relative hidden sm:block w-52 md:w-60">
          <i data-lucide="search" class="w-3.5 h-3.5 text-stone-400 absolute left-3 top-1/2 -translate-y-1/2"></i>
          <input
            type="text"
            id="search-input-desktop"
            placeholder="Buscar planta ou vaso..."
            class="w-full pl-8 pr-3 py-1.5 bg-white border border-cream-200 rounded-[3px] text-xs text-stone-800 placeholder:text-stone-400 focus:outline-none focus:border-moss-900 transition-colors"
          />
        </div>

        <button
          type="button"
          onclick="openApiSettingsModal()"
          title="Chave API do Gemini"
          class="inline-flex items-center justify-center bg-white hover:bg-cream-100 text-stone-600 border border-cream-200 w-8 h-8 rounded-[3px] transition-colors cursor-pointer"
        >
          <i data-lucide="key-round" class="w-3.5 h-3.5"></i>
        </button>

        <button
          type="button"
          onclick="exportBackupJSON()"
          title="Salvar Backup"
          class="inline-flex items-center justify-center bg-white hover:bg-cream-100 text-stone-600 border border-cream-200 w-8 h-8 rounded-[3px] transition-colors cursor-pointer"
        >
          <i data-lucide="download" class="w-3.5 h-3.5"></i>
        </button>

        <button
          type="button"
          id="btn-header-primary-action"
          onclick="handleHeaderPrimaryAction()"
          class="inline-flex items-center gap-1.5 bg-moss-900 hover:bg-moss-800 text-cream-50 text-xs font-medium px-3.5 py-2 rounded-[3px] transition-colors cursor-pointer"
        >
          <i data-lucide="plus" class="w-3.5 h-3.5"></i>
          <span id="header-primary-action-label">Nova Planta</span>
        </button>
      </div>
    </div>

    <!-- Sub-barra de Abas -->
    <div class="bg-white/70 border-t border-cream-200/80">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 flex items-center justify-between overflow-x-auto no-scrollbar">
        <div class="flex items-center gap-5 sm:gap-6 shrink-0">
          <button
            type="button"
            id="tab-btn-plants"
            onclick="switchMainTab('plants')"
            class="py-2.5 text-xs font-semibold border-b-2 border-moss-900 text-moss-900 inline-flex items-center gap-1.5 transition-colors cursor-pointer"
          >
            <span>Plantas</span>
            <span id="tab-count-plants" class="text-[11px] font-medium text-stone-500">21</span>
          </button>

          <button
            type="button"
            id="tab-btn-pots"
            onclick="switchMainTab('pots')"
            class="py-2.5 text-xs font-medium border-b-2 border-transparent text-stone-500 hover:text-moss-900 inline-flex items-center gap-1.5 transition-colors cursor-pointer"
          >
            <span>Vasos</span>
            <span id="tab-count-pots" class="text-[11px] font-medium text-stone-400">21</span>
          </button>
        </div>

        <button
          type="button"
          id="btn-batch-photos"
          onclick="openGalleryWizardModal()"
          class="text-[11px] font-medium text-sage-600 hover:text-moss-900 inline-flex items-center gap-1.5 py-1.5 cursor-pointer shrink-0 ml-4"
        >
          <i data-lucide="image" class="w-3.5 h-3.5"></i>
          <span>Galeria de Fotos</span>
        </button>
      </div>
    </div>
  </header>

  <!-- =====================================================================
       CONTEÚDO PRINCIPAL
  ====================================================================== -->
  <main class="flex-1 max-w-6xl w-full mx-auto px-4 sm:px-6 py-6 space-y-6">

    <!-- ABA 1: PLANTAS -->
    <div id="view-plants" class="space-y-5">
      <!-- Busca Mobile -->
      <div class="relative sm:hidden">
        <i data-lucide="search" class="w-4 h-4 text-stone-400 absolute left-3 top-1/2 -translate-y-1/2"></i>
        <input
          type="text"
          id="search-input-mobile"
          placeholder="Buscar planta ou vaso..."
          class="w-full pl-9 pr-4 py-2 bg-white border border-cream-200 rounded-[3px] text-sm text-stone-800 placeholder:text-stone-400 focus:outline-none focus:border-moss-900"
        />
      </div>

      <!-- Resumo Discreto + Filtros Integrados -->
      <section class="bg-white border border-cream-200 rounded-[3px] p-3.5 sm:px-5 sm:py-3.5 flex flex-col md:flex-row md:items-center justify-between gap-3">
        <div class="flex items-center gap-4 sm:gap-6 overflow-x-auto no-scrollbar text-xs">
          <button type="button" onclick="setQuickStatusFilter('all')" class="text-left shrink-0 cursor-pointer group">
            <span class="text-stone-400 block text-[11px]">Total</span>
            <span id="stat-total" class="font-display font-bold text-base text-moss-900">21</span>
          </button>

          <div class="h-6 w-px bg-cream-200 shrink-0"></div>

          <button type="button" onclick="setQuickStatusFilter('needs-water')" class="text-left shrink-0 cursor-pointer group">
            <span class="text-stone-400 group-hover:text-terracotta-600 block text-[11px]">Regar</span>
            <span id="stat-water" class="font-display font-bold text-base text-terracotta-500">0</span>
          </button>

          <div class="h-6 w-px bg-cream-200 shrink-0"></div>

          <button type="button" onclick="setQuickStatusFilter('needs-fertilize')" class="text-left shrink-0 cursor-pointer group">
            <span class="text-stone-400 group-hover:text-amber-700 block text-[11px]">Adubar</span>
            <span id="stat-fertilize" class="font-display font-bold text-base text-amber-700">0</span>
          </button>

          <div class="h-6 w-px bg-cream-200 shrink-0"></div>

          <button type="button" onclick="setQuickStatusFilter('propagating')" class="text-left shrink-0 cursor-pointer group">
            <span class="text-stone-400 group-hover:text-sage-600 block text-[11px]">Mudas</span>
            <span id="stat-propagation" class="font-display font-bold text-base text-sage-600">0</span>
          </button>
        </div>

        <div class="flex items-center gap-1.5 overflow-x-auto no-scrollbar pt-2 md:pt-0 border-t md:border-t-0 border-cream-100" id="status-filters">
          <button type="button" data-status="all" class="status-btn px-3 py-1.5 rounded-[3px] text-xs font-medium transition-colors whitespace-nowrap cursor-pointer bg-moss-900 text-white">
            Todas
          </button>
          <button type="button" data-status="needs-water" class="status-btn px-3 py-1.5 rounded-[3px] text-xs font-medium transition-colors whitespace-nowrap cursor-pointer text-stone-600 hover:bg-cream-100">
            Regar hoje
          </button>
          <button type="button" data-status="needs-fertilize" class="status-btn px-3 py-1.5 rounded-[3px] text-xs font-medium transition-colors whitespace-nowrap cursor-pointer text-stone-600 hover:bg-cream-100">
            Adubar
          </button>
          <button type="button" data-status="propagating" class="status-btn px-3 py-1.5 rounded-[3px] text-xs font-medium transition-colors whitespace-nowrap cursor-pointer text-stone-600 hover:bg-cream-100">
            Propagação
          </button>
        </div>
      </section>

      <!-- Grid Arejado das Plantas -->
      <section aria-label="Coleção de Plantas">
        <div id="plants-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4 sm:gap-5"></div>

        <div id="empty-state" class="hidden bg-white rounded-[3px] border border-cream-200 p-10 text-center max-w-sm mx-auto my-8">
          <p class="font-display text-base font-semibold text-moss-900">Nenhuma planta encontrada</p>
          <p class="text-xs text-stone-500 mt-1">Limpe os filtros para ver toda a sua coleção.</p>
          <button type="button" onclick="resetFilters()" class="mt-4 px-3.5 py-1.5 bg-sage-100 hover:bg-moss-900 hover:text-white text-moss-900 text-xs font-medium rounded-[3px] transition-colors cursor-pointer">
            Mostrar todas
          </button>
        </div>
      </section>
    </div>

    <!-- ABA 2: VASOS & MEDIDAS -->
    <div id="view-pots" class="hidden space-y-5 animate-fade-in">
      <section class="bg-white border border-cream-200 rounded-[3px] p-3.5 sm:px-5 sm:py-3.5 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
        <div class="flex items-center gap-5 text-xs">
          <div>
            <span class="text-stone-400 block text-[11px]">Total</span>
            <span id="pot-stat-total" class="font-display font-bold text-base text-moss-900">21</span>
          </div>
          <div class="h-6 w-px bg-cream-200"></div>
          <div>
            <span class="text-stone-400 block text-[11px]">Disponíveis</span>
            <span id="pot-stat-free" class="font-display font-bold text-base text-sage-600">0</span>
          </div>
          <div class="h-6 w-px bg-cream-200"></div>
          <div>
            <span class="text-stone-400 block text-[11px]">Em uso</span>
            <span id="pot-stat-used" class="font-display font-bold text-base text-stone-700">0</span>
          </div>
        </div>

        <div class="flex items-center gap-1.5 overflow-x-auto no-scrollbar">
          <button type="button" data-pot-filter="all" onclick="setPotAvailabilityFilter('all')" class="pot-filter-btn px-3 py-1.5 rounded-[3px] text-xs font-medium bg-moss-900 text-white cursor-pointer">
            Todos
          </button>
          <button type="button" data-pot-filter="free" onclick="setPotAvailabilityFilter('free')" class="pot-filter-btn px-3 py-1.5 rounded-[3px] text-xs font-medium text-stone-600 hover:bg-cream-100 cursor-pointer">
            Disponíveis
          </button>
          <button type="button" data-pot-filter="used" onclick="setPotAvailabilityFilter('used')" class="pot-filter-btn px-3 py-1.5 rounded-[3px] text-xs font-medium text-stone-600 hover:bg-cream-100 cursor-pointer">
            Em Uso
          </button>
        </div>
      </section>

      <section>
        <div id="pots-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4 sm:gap-5"></div>

        <div id="pots-empty-state" class="hidden bg-white rounded-[3px] border border-cream-200 p-10 text-center max-w-sm mx-auto my-8">
          <p class="font-display text-base font-semibold text-moss-900">Nenhum vaso neste filtro</p>
          <button type="button" onclick="openPotModal()" class="mt-4 px-4 py-2 bg-moss-900 text-white text-xs font-medium rounded-[3px] cursor-pointer">
            Registrar Vaso
          </button>
        </div>
      </section>
    </div>

  </main>

  <!-- Rodapé Discreto -->
  <footer class="border-t border-cream-200 bg-white/60 mt-10">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 py-5 flex flex-col sm:flex-row items-center justify-between gap-3 text-xs text-stone-400">
      <span>Meu Jardim • Armazenamento persistente (IndexedDB + Backup)</span>
      <div class="flex flex-wrap items-center gap-3">
        <button type="button" onclick="exportBackupJSON()" class="hover:text-moss-900 underline underline-offset-2 cursor-pointer">
          Exportar JSON
        </button>
        <label class="hover:text-moss-900 underline underline-offset-2 cursor-pointer">
          Importar JSON
          <input type="file" id="import-json-input" accept=".json" class="hidden" onchange="importBackupJSON(event)" />
        </label>
        <span>•</span>
        <button type="button" onclick="openResetConfirmModal()" class="text-terracotta-600 hover:text-terracotta-500 underline underline-offset-2 cursor-pointer">
          Restaurar padrão
        </button>
      </div>
    </div>
  </footer>

  <!-- =====================================================================
       MODAL 1: PRONTUÁRIO DA PLANTA (DETALHES, FOTOS, GEMINI & DIÁRIO)
  ====================================================================== -->
  <div id="plant-detail-modal" class="fixed inset-0 z-40 hidden bg-stone-900/50 backdrop-blur-xs overflow-y-auto p-3 sm:p-6 flex items-start sm:items-center justify-center">
    <div class="bg-cream-50 w-full max-w-3xl rounded-[3px] shadow-2xl border border-cream-200 overflow-hidden my-4 animate-fade-in">
      <!-- Topo -->
      <div class="bg-white px-4 sm:px-7 py-5 border-b border-cream-200 flex items-start justify-between gap-3">
        <div class="flex items-center gap-3.5 sm:gap-4 min-w-0">
          <label for="detail-profile-photo-input" title="Clique para subir foto da sua galeria" class="relative w-16 h-16 sm:w-20 sm:h-20 rounded-full bg-sage-50 border border-cream-200 flex items-center justify-center overflow-hidden shrink-0 cursor-pointer group">
            <img id="detail-avatar-img" src="" alt="" class="w-full h-full object-cover hidden" />
            <div id="detail-avatar-placeholder" class="w-full h-full flex items-center justify-center"></div>
            <div class="absolute inset-0 bg-moss-900/65 opacity-0 group-hover:opacity-100 transition-opacity flex items-center justify-center text-white text-[10px] font-medium text-center px-1">
              Galeria
            </div>
          </label>
          <input type="file" id="detail-profile-photo-input" accept="image/jpeg,image/png,image/webp,image/heic,image/heif,image/*" class="hidden" onchange="handleDetailProfilePhotoUpload(event)" />

          <div class="min-w-0">
            <div class="flex flex-wrap items-center gap-2">
              <h2 id="detail-common-name" class="font-display text-lg sm:text-2xl font-bold text-moss-900 leading-tight truncate">Planta</h2>
              <span id="detail-prop-badge" class="hidden text-[10px] font-semibold px-2 py-0.5 rounded-[3px] bg-sage-100 text-moss-900">
                Muda / Propagação
              </span>
            </div>
            <p id="detail-scientific-name" class="text-xs italic text-stone-500 mt-0.5 truncate">Nome científico</p>
            <div class="flex flex-wrap items-center gap-x-2.5 gap-y-1 mt-2 text-[11px] text-stone-600">
              <span id="detail-light" class="bg-cream-100 px-2 py-0.5 rounded-[3px]"></span>
              <span id="detail-water-freq" class="bg-cream-100 px-2 py-0.5 rounded-[3px]"></span>
              <span id="detail-fertilize-info" class="bg-cream-100 px-2 py-0.5 rounded-[3px]"></span>
              <span id="detail-pot-info" class="hidden bg-sage-100 text-moss-900 font-medium px-2 py-0.5 rounded-[3px]"></span>
            </div>
          </div>
        </div>

        <div class="flex items-center gap-1 shrink-0">
          <button type="button" onclick="openEditPlantModal()" title="Editar" class="p-2 text-stone-500 hover:text-moss-900 hover:bg-cream-100 rounded-[3px] transition-colors cursor-pointer">
            <i data-lucide="pencil" class="w-4 h-4"></i>
          </button>
          <button type="button" onclick="confirmDeleteCurrentPlant()" title="Excluir" class="p-2 text-stone-400 hover:text-terracotta-600 hover:bg-terracotta-100/50 rounded-[3px] transition-colors cursor-pointer">
            <i data-lucide="trash-2" class="w-4 h-4"></i>
          </button>
          <button type="button" onclick="closePlantDetailModal()" class="p-2 text-stone-500 hover:text-stone-800 hover:bg-cream-100 rounded-[3px] transition-colors cursor-pointer">
            <i data-lucide="x" class="w-5 h-5"></i>
          </button>
        </div>
      </div>

      <!-- Corpo -->
      <div class="p-4 sm:p-7 space-y-5 max-h-[82vh] overflow-y-auto">
        <!-- Ações Rápidas -->
        <div class="bg-white p-4 rounded-[3px] border border-cream-200 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
          <div class="flex flex-wrap items-center gap-2">
            <button type="button" onclick="waterCurrentPlant()" class="inline-flex items-center gap-1.5 bg-moss-900 hover:bg-moss-800 text-white text-xs font-medium px-3.5 py-2 rounded-[3px] transition-colors cursor-pointer">
              <i data-lucide="droplet" class="w-3.5 h-3.5"></i>
              Regar Hoje
            </button>

            <button type="button" onclick="fertilizeCurrentPlant()" class="inline-flex items-center gap-1.5 bg-sage-600 hover:bg-moss-900 text-white text-xs font-medium px-3.5 py-2 rounded-[3px] transition-colors cursor-pointer">
              <i data-lucide="sparkles" class="w-3.5 h-3.5"></i>
              Adubar Hoje
            </button>
          </div>

          <div class="flex flex-wrap items-center gap-1.5">
            <button type="button" data-care="mist" onclick="toggleCareChecklist('mist')" class="care-chip px-2.5 py-1.5 rounded-[3px] text-xs font-medium border transition-colors cursor-pointer">
              Borrifar
            </button>
            <button type="button" data-care="fertilize" onclick="toggleCareChecklist('fertilize')" class="care-chip px-2.5 py-1.5 rounded-[3px] text-xs font-medium border transition-colors cursor-pointer">
              Adubada
            </button>
            <button type="button" data-care="rotate" onclick="toggleCareChecklist('rotate')" class="care-chip px-2.5 py-1.5 rounded-[3px] text-xs font-medium border transition-colors cursor-pointer">
              Girar vaso
            </button>
          </div>
        </div>

        <!-- Caixa Gemini -->
        <div class="bg-white p-4 sm:p-5 rounded-[3px] border border-sage-500/25 space-y-3">
          <div class="flex items-center justify-between gap-2">
            <div class="flex items-center gap-2">
              <div class="w-6 h-6 rounded-[3px] bg-moss-900 text-white flex items-center justify-center shrink-0">
                <i data-lucide="sparkles" class="w-3.5 h-3.5"></i>
              </div>
              <div>
                <h3 class="font-display text-sm font-bold text-moss-900">Recomendação Gemini</h3>
                <p id="gemini-advice-timestamp" class="text-[11px] text-stone-400">Análise botânica</p>
              </div>
            </div>

            <button
              type="button"
              id="btn-refresh-gemini"
              onclick="generateGeminiPlantRecommendation(true)"
              class="inline-flex items-center gap-1.5 text-xs font-medium bg-sage-50 hover:bg-moss-900 hover:text-white text-moss-900 border border-sage-500/20 px-3 py-1.5 rounded-[3px] transition-colors cursor-pointer"
            >
              <i data-lucide="refresh-cw" class="w-3 h-3"></i>
              <span>Analisar Agora</span>
            </button>
          </div>

          <div id="gemini-advice-content" class="bg-cream-50 border border-cream-200/80 rounded-[3px] p-3.5 text-xs sm:text-sm text-stone-700 leading-relaxed">
            Clique em <strong>Analisar Agora</strong> para receber recomendações.
          </div>
        </div>

        <!-- Histórico de Fotos -->
        <div class="bg-white p-4 sm:p-5 rounded-[3px] border border-cream-200 space-y-3">
          <div class="flex items-center justify-between gap-2">
            <h3 class="font-display text-sm font-bold text-moss-900">Histórico de Fotos</h3>
            <label for="detail-history-photo-input" class="inline-flex items-center gap-1.5 text-xs font-medium bg-moss-900 hover:bg-moss-800 text-white px-3 py-1.5 rounded-[3px] transition-colors cursor-pointer">
              <i data-lucide="image" class="w-3.5 h-3.5"></i>
              <span>Adicionar da Galeria</span>
            </label>
            <input type="file" id="detail-history-photo-input" accept="image/jpeg,image/png,image/webp,image/heic,image/heif,image/*" class="hidden" onchange="handleDetailProfilePhotoUpload(event)" />
          </div>

          <div id="detail-photo-history-grid" class="grid grid-cols-3 sm:grid-cols-5 gap-2.5"></div>
        </div>

        <!-- Novo Marco + Linha do Tempo -->
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">
          <div class="lg:col-span-5 bg-white p-4 sm:p-5 rounded-[3px] border border-cream-200 space-y-3">
            <h3 class="font-display text-sm font-bold text-moss-900">Novo Registro</h3>

            <form id="add-growth-form" onsubmit="handleAddGrowthLog(event)" class="space-y-3">
              <div>
                <label class="block text-xs font-medium text-stone-600 mb-1">Evento</label>
                <select id="log-type" class="w-full text-xs sm:text-sm bg-cream-50 border border-cream-200 rounded-[3px] px-3 py-2 focus:outline-none focus:border-moss-900">
                  <option value="Nova folha">Nova folha / broto</option>
                  <option value="Adubação">Adubação realizada</option>
                  <option value="Propagação na água">Propagação / enraizamento</option>
                  <option value="Transplante">Troca de vaso</option>
                  <option value="Poda">Poda</option>
                  <option value="Observação">Observação</option>
                </select>
              </div>

              <div>
                <label class="block text-xs font-medium text-stone-600 mb-1">Data</label>
                <input type="date" id="log-date" required class="w-full text-xs sm:text-sm bg-cream-50 border border-cream-200 rounded-[3px] px-3 py-2 focus:outline-none focus:border-moss-900" />
              </div>

              <div>
                <label class="block text-xs font-medium text-stone-600 mb-1">Anotação</label>
                <textarea id="log-note" rows="2" placeholder="Ex: Broto novo surgindo..." class="w-full text-xs sm:text-sm bg-cream-50 border border-cream-200 rounded-[3px] px-3 py-2 focus:outline-none focus:border-moss-900"></textarea>
              </div>

              <div>
                <label class="block text-xs font-medium text-stone-600 mb-1">Foto da Galeria (opcional)</label>
                <input type="file" id="log-photo" accept="image/jpeg,image/png,image/webp,image/heic,image/heif,image/*" class="w-full text-xs text-stone-500 file:mr-2.5 file:py-1 file:px-2.5 file:rounded-[3px] file:border-0 file:text-xs file:font-medium file:bg-sage-100 file:text-moss-900 cursor-pointer" />
              </div>

              <button type="submit" class="w-full bg-moss-900 hover:bg-moss-800 text-white text-xs font-semibold py-2.5 rounded-[3px] transition-colors cursor-pointer">
                Salvar Registro
              </button>
            </form>
          </div>

          <div class="lg:col-span-7 bg-white p-4 sm:p-5 rounded-[3px] border border-cream-200">
            <h3 class="font-display text-sm font-bold text-moss-900 mb-3">Histórico de Cuidados</h3>
            <div id="detail-timeline" class="space-y-3 max-h-72 overflow-y-auto pr-1"></div>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- =====================================================================
       MODAL 2: CADASTRAR / EDITAR PLANTA
  ====================================================================== -->
  <div id="add-plant-modal" class="fixed inset-0 z-40 hidden bg-stone-900/50 backdrop-blur-xs overflow-y-auto p-3 sm:p-6 flex items-center justify-center">
    <div class="bg-white w-full max-w-lg rounded-[3px] shadow-2xl border border-cream-200 overflow-hidden animate-fade-in">
      <div class="px-6 py-4 border-b border-cream-200 flex items-center justify-between bg-cream-50">
        <h2 id="plant-form-modal-title" class="font-display text-base font-bold text-moss-900">Nova Planta</h2>
        <button type="button" onclick="closeAddPlantModal()" class="p-1 text-stone-400 hover:text-stone-700 cursor-pointer">
          <i data-lucide="x" class="w-5 h-5"></i>
        </button>
      </div>

      <form id="add-plant-form" onsubmit="handleSavePlantForm(event)" class="p-6 space-y-4 max-h-[85vh] overflow-y-auto">
        <input type="hidden" id="edit-plant-id" value="" />

        <div class="flex items-center gap-4 p-3 bg-cream-50 border border-cream-200 rounded-[3px]">
          <div class="w-16 h-16 rounded-full bg-white border border-cream-200 flex items-center justify-center overflow-hidden shrink-0">
            <img id="form-photo-preview" src="" alt="Prévia" class="w-full h-full object-cover hidden" />
            <div id="form-photo-placeholder" class="text-stone-400">
              <i data-lucide="image-plus" class="w-5 h-5"></i>
            </div>
          </div>

          <div class="flex-1 min-w-0 space-y-1">
            <p class="text-xs font-semibold text-stone-700">Foto de Perfil</p>
            <p id="form-photo-status" class="text-[11px] text-stone-500 truncate">Nenhuma foto selecionada</p>
            <div class="flex items-center gap-2 pt-0.5">
              <label for="new-plant-photo" class="inline-flex items-center gap-1 text-xs font-medium bg-moss-900 text-white px-2.5 py-1 rounded-[3px] cursor-pointer">
                Abrir Galeria
              </label>
              <button type="button" id="btn-remove-form-photo" onclick="clearFormPhoto()" class="hidden text-xs text-terracotta-600 hover:underline cursor-pointer">
                Remover
              </button>
            </div>
            <input type="file" id="new-plant-photo" accept="image/jpeg,image/png,image/webp,image/heic,image/heif,image/*" class="hidden" onchange="handleFormPhotoSelect(event)" />
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
          <div>
            <label class="block text-xs font-medium text-stone-700 mb-1">Nome Popular *</label>
            <input type="text" id="new-common-name" required placeholder="Ex: Costela-de-Adão" class="w-full text-sm bg-cream-50 border border-cream-200 rounded-[3px] px-3 py-2 focus:outline-none focus:border-moss-900" />
          </div>
          <div>
            <label class="block text-xs font-medium text-stone-700 mb-1">Nome Científico</label>
            <input type="text" id="new-scientific-name" placeholder="Ex: Monstera deliciosa" class="w-full text-sm italic bg-cream-50 border border-cream-200 rounded-[3px] px-3 py-2 focus:outline-none focus:border-moss-900" />
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
          <div>
            <label class="block text-xs font-medium text-stone-700 mb-1">Luminosidade</label>
            <select id="new-light" class="w-full text-sm bg-cream-50 border border-cream-200 rounded-[3px] px-3 py-2 focus:outline-none focus:border-moss-900">
              <option value="Luz Indireta Brilhante">Luz Indireta Brilhante</option>
              <option value="Meia-Sombra">Meia-Sombra</option>
              <option value="Sombra / Alta Umidade">Sombra / Alta Umidade</option>
            </select>
          </div>
          <div>
            <label class="block text-xs font-medium text-stone-700 mb-1">Rega (a cada X dias)</label>
            <input type="number" id="new-water-days" min="1" max="60" value="5" required class="w-full text-sm bg-cream-50 border border-cream-200 rounded-[3px] px-3 py-2 focus:outline-none focus:border-moss-900" />
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
          <div>
            <label class="block text-xs font-medium text-stone-700 mb-1">Adubação (dias)</label>
            <input type="number" id="new-fertilize-days" min="1" max="180" value="30" required class="w-full text-sm bg-cream-50 border border-cream-200 rounded-[3px] px-3 py-2 focus:outline-none focus:border-moss-900" />
          </div>
          <div>
            <label class="block text-xs font-medium text-stone-700 mb-1">Última Adubação</label>
            <input type="date" id="new-last-fertilized" class="w-full text-sm bg-cream-50 border border-cream-200 rounded-[3px] px-3 py-2 focus:outline-none focus:border-moss-900" />
          </div>
        </div>

        <div>
          <label class="block text-xs font-medium text-stone-700 mb-1">Vaso Vinculado</label>
          <select id="new-pot-id" class="w-full text-sm bg-cream-50 border border-cream-200 rounded-[3px] px-3 py-2 focus:outline-none focus:border-moss-900">
            <option value="">Sem vaso vinculado</option>
          </select>
        </div>

        <div>
          <label class="block text-xs font-medium text-stone-700 mb-1">Observação Atual</label>
          <input type="text" id="new-status" placeholder="Ex: Folhas saudáveis, em crescimento" class="w-full text-sm bg-cream-50 border border-cream-200 rounded-[3px] px-3 py-2 focus:outline-none focus:border-moss-900" />
        </div>

        <div>
          <label class="inline-flex items-center gap-2 text-xs text-stone-700 cursor-pointer">
            <input type="checkbox" id="new-propagating" class="rounded-none text-moss-900" />
            <span>Em propagação / muda</span>
          </label>
        </div>

        <div class="pt-3 border-t border-cream-200 flex items-center justify-end gap-2">
          <button type="button" onclick="closeAddPlantModal()" class="px-4 py-2 text-xs font-medium text-stone-600 hover:bg-cream-100 rounded-[3px] cursor-pointer">
            Cancelar
          </button>
          <button type="submit" id="plant-form-submit-btn" class="px-4 py-2 text-xs font-semibold bg-moss-900 hover:bg-moss-800 text-white rounded-[3px] cursor-pointer">
            Salvar Planta
          </button>
        </div>
      </form>
    </div>
  </div>

  <!-- =====================================================================
       MODAL 3: LIGHTBOX DE FOTO
  ====================================================================== -->
  <div id="photo-lightbox-modal" class="fixed inset-0 z-50 hidden bg-stone-950/90 backdrop-blur-xs p-4 flex items-center justify-center" onclick="closePhotoLightbox()">
    <div class="relative max-w-md w-full bg-white rounded-[3px] overflow-hidden shadow-2xl border border-cream-200" onclick="event.stopPropagation()">
      <img id="lightbox-img" src="" alt="Foto" class="w-full aspect-square object-cover bg-stone-900" />
      <div class="p-4 flex items-center justify-between gap-3 bg-white">
        <div>
          <p id="lightbox-date" class="text-xs font-semibold text-moss-900"></p>
          <p id="lightbox-caption" class="text-xs text-stone-500 mt-0.5"></p>
        </div>
        <div class="flex items-center gap-2">
          <button type="button" id="lightbox-set-profile-btn" class="px-3 py-1.5 bg-moss-900 text-white text-xs font-medium rounded-[3px] cursor-pointer">
            Usar no Perfil
          </button>
          <button type="button" onclick="closePhotoLightbox()" class="p-1.5 text-stone-400 hover:text-stone-700 cursor-pointer">
            <i data-lucide="x" class="w-5 h-5"></i>
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- =====================================================================
       MODAL 4: CONFIRMAÇÃO
  ====================================================================== -->
  <div id="confirm-modal" class="fixed inset-0 z-50 hidden bg-stone-900/50 backdrop-blur-xs p-4 flex items-center justify-center">
    <div class="bg-white w-full max-w-sm rounded-[3px] shadow-2xl border border-cream-200 p-6 space-y-4">
      <div>
        <h3 id="confirm-title" class="font-display text-base font-bold text-moss-900">Confirmar</h3>
        <p id="confirm-message" class="text-xs text-stone-600 mt-1">Tem certeza?</p>
      </div>
      <div class="flex justify-end gap-2 pt-2">
        <button type="button" onclick="closeConfirmModal()" class="px-4 py-2 text-xs font-medium text-stone-600 hover:bg-cream-100 rounded-[3px] cursor-pointer">
          Cancelar
        </button>
        <button type="button" id="confirm-yes-btn" class="px-4 py-2 text-xs font-semibold bg-terracotta-500 hover:bg-terracotta-600 text-white rounded-[3px] cursor-pointer">
          Confirmar
        </button>
      </div>
    </div>
  </div>

  <!-- =====================================================================
       MODAL 5: CADASTRAR / EDITAR VASO
  ====================================================================== -->
  <div id="pot-modal" class="fixed inset-0 z-40 hidden bg-stone-900/50 backdrop-blur-xs overflow-y-auto p-3 sm:p-6 flex items-center justify-center">
    <div class="bg-white w-full max-w-lg rounded-[3px] shadow-2xl border border-cream-200 overflow-hidden animate-fade-in">
      <div class="px-6 py-4 border-b border-cream-200 flex items-center justify-between bg-cream-50">
        <h2 id="pot-modal-title" class="font-display text-base font-bold text-moss-900">Registrar Vaso</h2>
        <button type="button" onclick="closePotModal()" class="p-1 text-stone-400 hover:text-stone-700 cursor-pointer">
          <i data-lucide="x" class="w-5 h-5"></i>
        </button>
      </div>

      <form id="pot-form" onsubmit="handleSavePotForm(event)" class="p-6 space-y-4 max-h-[85vh] overflow-y-auto">
        <input type="hidden" id="edit-pot-id" value="" />

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
          <div>
            <label class="block text-xs font-medium text-stone-700 mb-1">Nome / Modelo *</label>
            <input type="text" id="pot-name" required placeholder="Ex: Vaso Terracota Médio" class="w-full text-sm bg-cream-50 border border-cream-200 rounded-[3px] px-3 py-2 focus:outline-none focus:border-moss-900" />
          </div>
          <div>
            <label class="block text-xs font-medium text-stone-700 mb-1">Material</label>
            <select id="pot-material" class="w-full text-sm bg-cream-50 border border-cream-200 rounded-[3px] px-3 py-2 focus:outline-none focus:border-moss-900">
              <option value="Cerâmica / Terracota">Cerâmica / Terracota</option>
              <option value="Plástico / Polietileno">Plástico / Polietileno</option>
              <option value="Cimento / Concreto">Cimento / Concreto</option>
              <option value="Kokedama (Fibra de Coco)">Kokedama (Fibra de Coco)</option>
              <option value="Vidro / Cachepô">Vidro / Cachepô</option>
            </select>
          </div>
        </div>

        <div class="bg-cream-50 border border-cream-200 p-3.5 rounded-[3px] space-y-2.5">
          <div class="flex items-center justify-between">
            <span class="text-xs font-semibold text-stone-700">Medidas (cm)</span>
            <span id="pot-live-volume" class="text-xs font-semibold text-sage-600">~0.0 L</span>
          </div>

          <div class="grid grid-cols-3 gap-2.5">
            <div>
              <label class="block text-[11px] text-stone-500 mb-1">Boca (cm) *</label>
              <input type="number" step="0.5" min="1" id="pot-diameter-top" required placeholder="18" oninput="updatePotLiveVolume()" class="w-full text-sm bg-white border border-cream-200 rounded-[3px] px-2.5 py-1.5 focus:outline-none focus:border-moss-900" />
            </div>
            <div>
              <label class="block text-[11px] text-stone-500 mb-1">Altura (cm) *</label>
              <input type="number" step="0.5" min="1" id="pot-height" required placeholder="16" oninput="updatePotLiveVolume()" class="w-full text-sm bg-white border border-cream-200 rounded-[3px] px-2.5 py-1.5 focus:outline-none focus:border-moss-900" />
            </div>
            <div>
              <label class="block text-[11px] text-stone-500 mb-1">Base (cm)</label>
              <input type="number" step="0.5" min="1" id="pot-diameter-bottom" placeholder="13" oninput="updatePotLiveVolume()" class="w-full text-sm bg-white border border-cream-200 rounded-[3px] px-2.5 py-1.5 focus:outline-none focus:border-moss-900" />
            </div>
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
          <div>
            <label class="block text-xs font-medium text-stone-700 mb-1">Cor / Acabamento</label>
            <input type="text" id="pot-color" placeholder="Ex: Terracota, Branco" class="w-full text-sm bg-cream-50 border border-cream-200 rounded-[3px] px-3 py-2 focus:outline-none focus:border-moss-900" />
          </div>
          <div class="flex items-end pb-2">
            <label class="inline-flex items-center gap-2 text-xs text-stone-700 cursor-pointer">
              <input type="checkbox" id="pot-drainage" checked class="rounded-none text-moss-900" />
              <span>Possui furo de drenagem</span>
            </label>
          </div>
        </div>

        <div>
          <label class="block text-xs font-medium text-stone-700 mb-1">Planta Ocupante</label>
          <select id="pot-plant-id" class="w-full text-sm bg-cream-50 border border-cream-200 rounded-[3px] px-3 py-2 focus:outline-none focus:border-moss-900">
            <option value="">Disponível (Vazio)</option>
          </select>
        </div>

        <div class="pt-3 border-t border-cream-200 flex items-center justify-end gap-2">
          <button type="button" onclick="closePotModal()" class="px-4 py-2 text-xs font-medium text-stone-600 hover:bg-cream-100 rounded-[3px] cursor-pointer">
            Cancelar
          </button>
          <button type="submit" class="px-4 py-2 text-xs font-semibold bg-moss-900 hover:bg-moss-800 text-white rounded-[3px] cursor-pointer">
            Salvar Vaso
          </button>
        </div>
      </form>
    </div>
  </div>

  <!-- =====================================================================
       MODAL 6: CONFIGURAÇÃO CHAVE GEMINI
  ====================================================================== -->
  <div id="api-settings-modal" class="fixed inset-0 z-50 hidden bg-stone-900/50 backdrop-blur-xs p-4 flex items-center justify-center">
    <div class="bg-white w-full max-w-md rounded-[3px] shadow-2xl border border-cream-200 overflow-hidden animate-fade-in">
      <div class="px-6 py-4 border-b border-cream-200 flex items-center justify-between bg-cream-50">
        <h3 class="font-display text-base font-bold text-moss-900">Chave API do Gemini</h3>
        <button type="button" onclick="closeApiSettingsModal()" class="p-1 text-stone-400 hover:text-stone-700 cursor-pointer">
          <i data-lucide="x" class="w-5 h-5"></i>
        </button>
      </div>

      <div class="p-6 space-y-4">
        <p class="text-xs text-stone-600 leading-relaxed">
          Para análises com foto no Safari/iPhone, cole sua chave gratuita do <strong>Google AI Studio</strong> (salva apenas neste dispositivo).
        </p>

        <div>
          <label class="block text-xs font-medium text-stone-700 mb-1">Chave API</label>
          <input
            type="password"
            id="gemini-api-key-input"
            placeholder="AIzaSy..."
            class="w-full text-sm bg-cream-50 border border-cream-200 rounded-[3px] px-3 py-2 focus:outline-none focus:border-moss-900"
          />
        </div>

        <div class="flex items-center justify-between pt-2 border-t border-cream-200">
          <button type="button" onclick="clearGeminiApiKey()" class="text-xs text-terracotta-600 hover:underline cursor-pointer">
            Limpar chave
          </button>
          <div class="flex items-center gap-2">
            <button type="button" onclick="closeApiSettingsModal()" class="px-3.5 py-2 text-xs text-stone-600 hover:bg-cream-100 rounded-[3px] cursor-pointer">
              Cancelar
            </button>
            <button type="button" onclick="saveGeminiApiKey()" class="px-4 py-2 text-xs font-semibold bg-moss-900 text-white rounded-[3px] cursor-pointer">
              Salvar
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- =====================================================================
       MODAL 7: GALERIA GUIADA POR PLANTA
  ====================================================================== -->
  <div id="batch-match-modal" class="fixed inset-0 z-50 hidden bg-stone-900/50 backdrop-blur-xs overflow-y-auto p-3 sm:p-6 flex items-center justify-center">
    <div class="bg-white w-full max-w-2xl rounded-[3px] shadow-2xl border border-cream-200 overflow-hidden animate-fade-in">
      <div class="px-6 py-4 border-b border-cream-200 flex items-center justify-between bg-cream-50">
        <div>
          <h3 class="font-display text-base font-bold text-moss-900">Fotos da Galeria por Planta</h3>
          <p class="text-xs text-stone-500">Toque em <strong>Galeria</strong> ao lado de cada planta para selecionar a foto</p>
        </div>
        <button type="button" onclick="closeBatchMatchModal()" class="p-1 text-stone-400 hover:text-stone-700 cursor-pointer">
          <i data-lucide="x" class="w-5 h-5"></i>
        </button>
      </div>

      <div id="batch-match-list" class="p-4 sm:p-5 space-y-2.5 max-h-[68vh] overflow-y-auto"></div>

      <div class="px-6 py-4 border-t border-cream-200 bg-cream-50 flex items-center justify-between gap-2">
        <span id="gallery-wizard-progress" class="text-xs text-stone-500">0 fotos da galeria vinculadas</span>
        <button type="button" onclick="closeBatchMatchModal()" class="px-4 py-2 text-xs font-semibold bg-moss-900 hover:bg-moss-800 text-white rounded-[3px] cursor-pointer">
          Concluir
        </button>
      </div>
    </div>
  </div>

  <!-- =====================================================================
       JAVASCRIPT COMPLETO (LIMPO E OTIMIZADO)
  ====================================================================== -->
  <script>
    const STORAGE_KEY = 'meu_jardim_botanico_master';
    const POTS_STORAGE_KEY = 'meu_jardim_vasos_master';
    const GEMINI_KEY_STORAGE = 'meu_jardim_gemini_key';

    const IDB_NAME = 'MeuJardimPersistentDB';
    const IDB_STORE = 'appState';

    function openJardimDB() {
      return new Promise((resolve, reject) => {
        if (!window.indexedDB) return reject(new Error('IndexedDB indisponível'));
        const req = indexedDB.open(IDB_NAME, 1);
        req.onupgradeneeded = () => {
          const db = req.result;
          if (!db.objectStoreNames.contains(IDB_STORE)) {
            db.createObjectStore(IDB_STORE);
          }
        };
        req.onsuccess = () => resolve(req.result);
        req.onerror = () => reject(req.error);
      });
    }

    async function saveToIndexedDB(data) {
      try {
        const db = await openJardimDB();
        const tx = db.transaction(IDB_STORE, 'readwrite');
        tx.objectStore(IDB_STORE).put(data, 'currentSnapshot');
      } catch (e) {}
    }

    async function loadFromIndexedDB() {
      try {
        const db = await openJardimDB();
        return await new Promise((resolve) => {
          const tx = db.transaction(IDB_STORE, 'readonly');
          const req = tx.objectStore(IDB_STORE).get('currentSnapshot');
          req.onsuccess = () => resolve(req.result || null);
          req.onerror = () => resolve(null);
        });
      } catch (e) {
        return null;
      }
    }

    function refreshIcons() {
      if (typeof lucide !== 'undefined' && typeof lucide.createIcons === 'function') {
        try { lucide.createIcons(); } catch (e) {}
      }
    }

    let state = {
      plants: [],
      pots: [],
      activeTab: 'plants',
      potAvailabilityFilter: 'all',
      searchQuery: '',
      statusFilter: 'all',
      selectedPlantId: null,
      pendingCardPhotoPlantId: null,
      formTempPhoto: null,
      isGeminiLoading: false
    };

    function getRelativeDateISO(daysOffset = 0) {
      const d = new Date();
      d.setDate(d.getDate() + daysOffset);
      return d.toISOString().split('T')[0];
    }

    function formatDateBR(isoStr) {
      if (!isoStr) return '';
      const parts = isoStr.split('-');
      if (parts.length !== 3) return isoStr;
      return `${parts[2]}/${parts[1]}/${parts[0]}`;
    }

    function daysBetween(isoStart, isoEnd) {
      const start = new Date(isoStart + 'T00:00:00');
      const end = new Date(isoEnd + 'T00:00:00');
      return Math.round((end - start) / (1000 * 60 * 60 * 24));
    }

    function getWaterStatus(plant) {
      const today = getRelativeDateISO(0);
      const elapsed = Math.max(0, daysBetween(plant.lastWatered, today));
      const freq = Math.max(1, Number(plant.waterFreqDays) || 5);
      const remaining = freq - elapsed;

      if (remaining < 0) {
        const overdue = Math.abs(remaining);
        return {
          needsWater: true,
          label: overdue === 1 ? 'Atrasada 1d' : `Atrasada ${overdue}d`,
          barColor: 'bg-terracotta-500',
          progressPct: 100
        };
      } else if (remaining === 0) {
        return {
          needsWater: true,
          label: 'Hoje',
          barColor: 'bg-terracotta-500',
          progressPct: 100
        };
      } else {
        const pct = Math.min(100, Math.round((elapsed / freq) * 100));
        return {
          needsWater: false,
          label: remaining === 1 ? 'Amanhã' : `Em ${remaining}d`,
          barColor: 'bg-sage-500',
          progressPct: pct
        };
      }
    }

    function getFertilizeStatus(plant) {
      const interval = Math.max(1, Number(plant.fertilizeIntervalDays) || 30);
      if (!plant.lastFertilizedDate) {
        return {
          daysSince: null,
          needsFertilize: true,
          label: 'Pendente',
          textClass: 'text-amber-700 font-medium'
        };
      }
      const today = getRelativeDateISO(0);
      const daysSince = Math.max(0, daysBetween(plant.lastFertilizedDate, today));
      const needsFertilize = daysSince >= interval;

      return {
        daysSince,
        needsFertilize,
        label: daysSince === 0 ? 'Hoje' : `Há ${daysSince}d`,
        textClass: needsFertilize ? 'text-amber-700 font-medium' : 'text-stone-600'
      };
    }

    function getDefaultBotanicalPortrait(plant) {
      const keyStr = `${plant.id || ''} ${plant.commonName || ''} ${plant.scientificName || ''}`.toLowerCase();
      const matchers = [
        [['begonia', 'begônia', 'maculata'], 'begonia_maculata'],
        [['samambaia'], 'samambaia'],
        [['twister', 'batom'], 'twister'],
        [['gymnocalycium', 'cacto-estrela'], 'cacto_estrela'],
        [['opuntia', 'orelha-de-coelho'], 'opuntia'],
        [['ficus', 'tineke'], 'ficus'],
        [['fascinator'], 'maranta_red'],
        [['maranta-flor', 'riscada'], 'maranta_flor'],
        [['melancia-laranja', 'cachepô laranja'], 'melancia_laranja'],
        [['melancia-terracota', 'vaso terracota'], 'melancia_terracota'],
        [['peperomia-estante'], 'scandens_estante'],
        [['pimenta', 'capsicum'], 'pimenta'],
        [['peperomia-melancia', 'muda'], 'peperomia_muda'],
        [['angolensis', 'lança'], 'sansevieria'],
        [['pendente'], 'pendente'],
        [['monstera', 'costela'], 'monstera'],
        [['dieffenbachia', 'comigo'], 'dieffenbachia'],
        [['anthurium', 'antúrio'], 'anthurium'],
        [['makoyana', 'kokedama'], 'maranta'],
        [['tricolor', 'clusiifolia'], 'tricolor'],
        [['scandens'], 'scandens']
      ];

      const found = matchers.find(([terms]) => terms.some(t => keyStr.includes(t)));
      const motif = found ? found[1] : 'default';

      const svgs = {
        begonia_maculata: `<svg viewBox="0 0 120 120" class="w-full h-full"><rect width="120" height="120" fill="#EEF2EC"/><rect x="38" y="78" width="44" height="28" rx="3" fill="#2A4A35"/><line x1="48" y1="106" x2="48" y2="114" stroke="#C99A63" stroke-width="3"/><line x1="72" y1="106" x2="72" y2="114" stroke="#C99A63" stroke-width="3"/><path d="M54 78 L46 22 M66 78 L72 26" stroke="#36593E" stroke-width="2.2"/><path d="M48 48 C28 38 22 18 36 14 C46 18 50 34 48 48 Z" fill="#294D38"/><circle cx="34" cy="24" r="2.2" fill="#F4F6F0"/><circle cx="39" cy="31" r="2" fill="#F4F6F0"/><circle cx="33" cy="36" r="1.8" fill="#F4F6F0"/><path d="M68 44 C88 34 94 16 80 12 C70 16 66 30 68 44 Z" fill="#294D38"/><circle cx="80" cy="22" r="2.2" fill="#F4F6F0"/><circle cx="75" cy="29" r="2" fill="#F4F6F0"/><path d="M66 58 C84 52 92 40 82 34 C74 36 68 46 66 58 Z" fill="#6E2832"/></svg>`,
        samambaia: `<svg viewBox="0 0 120 120" class="w-full h-full"><rect width="120" height="120" fill="#EEF2EE"/><rect x="42" y="74" width="36" height="22" rx="3" fill="#232926"/><path d="M60 76 C42 54 24 46 14 54 M60 76 C46 42 36 24 28 16 M60 76 C66 38 72 20 78 14 M60 76 C78 50 96 44 106 54 M60 76 C52 86 46 98 44 108 M60 76 C70 86 76 98 78 108" stroke="#366647" stroke-width="3.2" stroke-linecap="round" fill="none"/></svg>`,
        twister: `<svg viewBox="0 0 120 120" class="w-full h-full"><rect width="120" height="120" fill="#EDF1EE"/><path d="M32 62 L88 62 Q86 96 60 96 Q34 96 32 62 Z" fill="#262B28"/><path d="M40 62 C36 80 34 94 38 106 M58 62 C56 84 54 100 58 112 M78 62 C82 78 84 90 80 102" stroke="#2D543D" stroke-width="3.5" stroke-linecap="round" fill="none"/><circle cx="38" cy="76" r="4.5" fill="#467358"/><circle cx="57" cy="86" r="4.5" fill="#467358"/><circle cx="80" cy="80" r="4.5" fill="#467358"/></svg>`,
        cacto_estrela: `<svg viewBox="0 0 120 120" class="w-full h-full"><rect width="120" height="120" fill="#F2EFEA"/><path d="M40 66 L80 66 Q78 98 60 98 Q42 98 40 66 Z" fill="#EFECE6" stroke="#D6D1C7"/><ellipse cx="60" cy="58" rx="16" ry="14" fill="#2D4A38"/><path d="M60 44 L60 72 M48 48 L52 70 M72 48 L68 70" stroke="#7A947E" stroke-width="1.5"/></svg>`,
        opuntia: `<svg viewBox="0 0 120 120" class="w-full h-full"><rect width="120" height="120" fill="#F3EFEA"/><path d="M40 68 L80 68 Q78 98 60 98 Q42 98 40 68 Z" fill="#B5583B"/><ellipse cx="60" cy="56" rx="7" ry="12" fill="#3D6349"/><ellipse cx="47" cy="54" rx="6" ry="10" transform="rotate(-24 47 54)" fill="#4A7357"/><ellipse cx="60" cy="36" rx="4.5" ry="11" fill="#4A7357"/><ellipse cx="71" cy="42" rx="4.5" ry="10" transform="rotate(24 71 42)" fill="#588264"/></svg>`,
        ficus: `<svg viewBox="0 0 120 120" class="w-full h-full"><rect width="120" height="120" fill="#EEF2EE"/><polygon points="40,78 80,78 74,110 46,110" fill="#B36749"/><path d="M60 78 L56 26" stroke="#4D3E36" stroke-width="3"/><ellipse cx="42" cy="48" rx="14" ry="8" transform="rotate(-25 42 48)" fill="#355943" stroke="#EEDBC5" stroke-width="2.5"/><ellipse cx="74" cy="52" rx="13" ry="7" transform="rotate(20 74 52)" fill="#355943" stroke="#EEDBC5" stroke-width="2.5"/><path d="M56 26 L56 12" stroke="#C96459" stroke-width="3.5" stroke-linecap="round"/></svg>`,
        maranta_red: `<svg viewBox="0 0 120 120" class="w-full h-full"><rect width="120" height="120" fill="#EDF1EE"/><polygon points="38,68 82,68 76,98 44,98" fill="#232926"/><ellipse cx="48" cy="72" rx="13" ry="18" transform="rotate(-18 48 72)" fill="#244734" stroke="#C7586A" stroke-width="1.5"/><ellipse cx="74" cy="68" rx="12" ry="16" transform="rotate(24 74 68)" fill="#53785B" stroke="#C7586A" stroke-width="1.5"/></svg>`,
        maranta_flor: `<svg viewBox="0 0 120 120" class="w-full h-full"><rect width="120" height="120" fill="#F2EFEA"/><polygon points="38,68 82,68 76,102 44,102" fill="#593326"/><path d="M40 68 L32 32 M80 68 L88 30" stroke="#4E6E52" stroke-width="1.5"/><circle cx="88" cy="30" r="3" fill="#D4A6E3"/><ellipse cx="38" cy="74" rx="14" ry="10" transform="rotate(-20 38 74)" fill="#2C523D" stroke="#D97B84" stroke-width="1.4"/><ellipse cx="62" cy="70" rx="13" ry="10" fill="#3A664D" stroke="#D97B84" stroke-width="1.4"/><ellipse cx="84" cy="74" rx="13" ry="10" transform="rotate(20 84 74)" fill="#2C523D" stroke="#D97B84" stroke-width="1.4"/></svg>`,
        melancia_laranja: `<svg viewBox="0 0 120 120" class="w-full h-full"><rect width="120" height="120" fill="#F4EFEA"/><path d="M34 68 L86 68 Q84 102 60 102 Q36 102 34 68 Z" fill="#C45C27"/><ellipse cx="46" cy="54" rx="12" ry="15" transform="rotate(-16 46 54)" fill="#2E5740"/><ellipse cx="46" cy="54" rx="6" ry="9" transform="rotate(-16 46 54)" fill="#B8CFC0"/><ellipse cx="72" cy="52" rx="12" ry="15" transform="rotate(18 72 52)" fill="#2E5740"/><ellipse cx="72" cy="52" rx="6" ry="9" transform="rotate(18 72 52)" fill="#B8CFC0"/></svg>`,
        melancia_terracota: `<svg viewBox="0 0 120 120" class="w-full h-full"><rect width="120" height="120" fill="#F2EFEA"/><polygon points="34,68 86,68 78,104 42,104" fill="#C77450"/><path d="M56 68 L28 58 M64 68 L92 60" stroke="#A84B4B" stroke-width="2"/><ellipse cx="44" cy="48" rx="11" ry="13" fill="#2E5740"/><ellipse cx="44" cy="48" rx="5" ry="7" fill="#BDD4C5"/><ellipse cx="72" cy="50" rx="11" ry="13" fill="#2E5740"/><ellipse cx="72" cy="50" rx="5" ry="7" fill="#BDD4C5"/></svg>`,
        scandens_estante: `<svg viewBox="0 0 120 120" class="w-full h-full"><rect width="120" height="120" fill="#F2EFEA"/><polygon points="34,66 86,66 78,106 42,106" fill="#C46E4B"/><path d="M60 66 L52 34 M60 66 L70 28 M60 66 L42 46" stroke="#365E47" stroke-width="2"/><circle cx="52" cy="42" r="7.5" fill="#466E54"/><circle cx="70" cy="36" r="7.5" fill="#82A687"/><circle cx="44" cy="52" r="7" fill="#5D876B"/></svg>`,
        pimenta: `<svg viewBox="0 0 120 120" class="w-full h-full"><rect width="120" height="120" fill="#ECEEE9"/><polygon points="36,78 84,78 76,112 44,112" fill="#636B69"/><path d="M60 78 L60 34 M60 66 L40 50 M60 58 L80 44" stroke="#2D523B" stroke-width="2.5"/><path d="M38 48 C33 36 37 26 43 29 C45 37 42 44 38 48 Z" fill="#D93829"/><path d="M82 42 C87 30 83 20 77 23 C75 31 78 38 82 42 Z" fill="#E87A24"/><path d="M59 32 C56 18 61 10 66 14 C67 22 63 28 59 32 Z" fill="#D93829"/></svg>`,
        peperomia_muda: `<svg viewBox="0 0 120 120" class="w-full h-full"><rect width="120" height="120" fill="#F3EFEA"/><path d="M28 74 Q60 70 92 74 L84 106 Q60 112 36 106 Z" fill="#C9734B"/><path d="M60 74 L60 40" stroke="#857463" stroke-width="3.2" stroke-linecap="round"/><ellipse cx="47" cy="46" rx="11" ry="14" transform="rotate(-18 47 46)" fill="#587061"/><ellipse cx="73" cy="50" rx="10" ry="13" transform="rotate(22 73 50)" fill="#7B8C7E"/></svg>`,
        sansevieria: `<svg viewBox="0 0 120 120" class="w-full h-full"><rect width="120" height="120" fill="#EFECE4"/><polygon points="32,74 88,74 80,110 40,110" fill="#B86B4B"/><path d="M60 74 L28 36 M60 74 L46 22 M60 74 L62 16 M60 74 L80 26 M60 74 L92 44" stroke="#254835" stroke-width="4" stroke-linecap="round"/></svg>`,
        pendente: `<svg viewBox="0 0 120 120" class="w-full h-full"><rect width="120" height="120" fill="#EDF2EE"/><path d="M60 6 L34 42 M60 6 L86 42" stroke="#2B332E" stroke-width="1.5"/><rect x="32" y="42" width="56" height="16" rx="3" fill="#232926"/><path d="M36 52 C28 72 26 90 34 104 M54 52 C52 78 48 96 54 110 M72 52 C74 76 78 94 72 108 M86 52 C92 70 94 86 86 98" stroke="#365E47" stroke-width="2" fill="none"/><circle cx="32" cy="70" r="6" fill="#2E543E"/><circle cx="52" cy="80" r="6.5" fill="#5C856B"/><circle cx="74" cy="76" r="6" fill="#2E543E"/></svg>`,
        monstera: `<svg viewBox="0 0 120 120" class="w-full h-full"><rect width="120" height="120" fill="#E8EFEA"/><path d="M60 112 C58 84 55 68 50 54" stroke="#1F3A2B" stroke-width="3" fill="none" stroke-linecap="round"/><path d="M52 20 C78 18 96 36 92 62 C89 82 70 92 52 88 C34 84 24 64 28 42 C31 28 40 21 52 20 Z" fill="#2D4F3C"/><path d="M56 42 L84 36 M56 56 L86 55 M55 70 L78 75 M52 44 L32 39 M52 58 L31 58" stroke="#E8EFEA" stroke-width="3.2" stroke-linecap="round"/></svg>`,
        dieffenbachia: `<svg viewBox="0 0 120 120" class="w-full h-full"><rect width="120" height="120" fill="#EEF2EC"/><rect x="38" y="76" width="44" height="32" rx="3" fill="#2A4A35"/><path d="M60 76 L60 46" stroke="#4D6E52" stroke-width="3.5"/><path d="M60 58 C36 50 24 34 32 22 C44 22 56 38 60 58 Z" fill="#274A36"/><path d="M60 50 C84 42 96 26 88 14 C76 14 64 30 60 50 Z" fill="#274A36"/><circle cx="42" cy="35" r="3" fill="#E6EBC8"/><circle cx="76" cy="28" r="3" fill="#E6EBC8"/></svg>`,
        anthurium: `<svg viewBox="0 0 120 120" class="w-full h-full"><rect width="120" height="120" fill="#F4EFEA"/><path d="M36 74 L84 74 Q82 108 60 108 Q38 108 36 74 Z" fill="#F2F0EB" stroke="#DCD8CE"/><path d="M60 74 L60 36" stroke="#2D4E3B" stroke-width="2.5"/><path d="M60 16 C73 16 80 28 60 46 C40 28 47 16 60 16 Z" fill="#59283B"/><path d="M58 64 C36 60 28 72 42 82 C52 80 58 72 58 64 Z" fill="#234231"/><path d="M62 64 C84 60 92 72 78 82 C68 80 62 72 62 64 Z" fill="#234231"/></svg>`,
        maranta: `<svg viewBox="0 0 120 120" class="w-full h-full"><rect width="120" height="120" fill="#EFECE4"/><circle cx="60" cy="94" r="19" fill="#5E402D"/><ellipse cx="60" cy="46" rx="22" ry="30" fill="#2C4F3B"/><ellipse cx="60" cy="46" rx="15" ry="22" fill="#A6C2AE"/><path d="M60 18 L60 74 M60 32 L46 26 M60 44 L44 39 M60 32 L74 26 M60 44 L76 39" stroke="#1E3829" stroke-width="2" stroke-linecap="round"/></svg>`,
        tricolor: `<svg viewBox="0 0 120 120" class="w-full h-full"><rect width="120" height="120" fill="#F4EFEA"/><path d="M60 108 L60 58" stroke="#A64B59" stroke-width="3"/><path d="M60 62 C34 54 26 34 38 24 C50 28 58 44 60 62 Z" fill="#F2E9C9" stroke="#C96474" stroke-width="2"/><path d="M60 58 C86 50 94 30 82 20 C70 24 62 40 60 58 Z" fill="#F2E9C9" stroke="#C96474" stroke-width="2"/></svg>`,
        scandens: `<svg viewBox="0 0 120 120" class="w-full h-full"><rect width="120" height="120" fill="#EDF2EC"/><polygon points="40,78 80,78 74,110 46,110" fill="#8C543E"/><path d="M60 78 C44 60 32 52 22 48 M60 78 C76 60 88 52 98 48 M60 78 L60 34" stroke="#7A4C46" stroke-width="2" fill="none"/><circle cx="38" cy="56" r="7.5" fill="#466E54"/><circle cx="82" cy="56" r="7.5" fill="#466E54"/><circle cx="60" cy="40" r="8.5" fill="#7FA385"/></svg>`,
        default: `<svg viewBox="0 0 120 120" class="w-full h-full"><rect width="120" height="120" fill="#EDF2EE"/><path d="M60 110 L60 52" stroke="#223D2E" stroke-width="2.5"/><path d="M60 70 C40 68 30 52 36 38 C48 40 58 52 60 70 Z" fill="#3B614B"/><path d="M60 60 C80 58 90 42 84 28 C72 30 62 42 60 60 Z" fill="#234030"/></svg>`
      };
      return svgs[motif] || svgs.default;
    }

    function processImageFile(file) {
      return new Promise((resolve, reject) => {
        if (!file || !file.type.startsWith('image/')) {
          reject(new Error('Selecione uma imagem válida.'));
          return;
        }
        const reader = new FileReader();
        reader.onload = (e) => {
          const img = new Image();
          img.onload = () => {
            const canvas = document.createElement('canvas');
            const targetSize = 400;
            canvas.width = targetSize;
            canvas.height = targetSize;

            const minSide = Math.min(img.width, img.height);
            const sx = (img.width - minSide) / 2;
            const sy = (img.height - minSide) / 2;

            const ctx = canvas.getContext('2d');
            ctx.drawImage(img, sx, sy, minSide, minSide, 0, 0, targetSize, targetSize);
            resolve(canvas.toDataURL('image/jpeg', 0.8));
          };
          img.onerror = () => reject(new Error('Erro ao processar imagem.'));
          img.src = e.target.result;
        };
        reader.onerror = () => reject(new Error('Erro ao ler arquivo.'));
        reader.readAsDataURL(file);
      });
    }

    function showToast(message, type = 'success') {
      const container = document.getElementById('toast-container');
      const toast = document.createElement('div');
      const bg = type === 'error' ? 'bg-terracotta-600' : 'bg-moss-900';
      toast.className = `${bg} text-white text-xs font-medium px-4 py-2.5 rounded-[3px] shadow-lg flex items-center gap-2 animate-fade-in pointer-events-auto max-w-xs`;
      toast.innerHTML = `<i data-lucide="${type === 'error' ? 'alert-circle' : 'check'}" class="w-4 h-4 shrink-0"></i><span>${message}</span>`;
      container.appendChild(toast);
      refreshIcons();
      setTimeout(() => {
        toast.style.opacity = '0';
        toast.style.transition = 'opacity 0.2s ease';
        setTimeout(() => toast.remove(), 220);
      }, 2600);
    }

    // =========================================================================
    // COLEÇÃO COMPLETA DAS 21 PLANTAS E 21 VASOS
    // =========================================================================
    function getInitialSeedPlants() {
      return [
        {
          id: 'plant-begonia-maculata',
          commonName: 'Begônia-maculata',
          scientificName: 'Begonia maculata',
          light: 'Luz Indireta Brilhante',
          waterFreqDays: 5,
          lastWatered: getRelativeDateISO(-2),
          fertilizeIntervalDays: 25,
          lastFertilizedDate: getRelativeDateISO(-12),
          status: 'Tutorada com hastes altas e folhas pintalgadas',
          isPropagating: false,
          photo: null,
          photoHistory: [],
          geminiAdvice: null,
          checklist: { mist: false, fertilize: true, rotate: true },
          logs: [{ id: 'l-bm1', date: getRelativeDateISO(-2), type: 'Nova folha', note: 'Folha nova no topo e hastes bem tutoradas no cachepô verde.' }]
        },
        {
          id: 'plant-monstera',
          commonName: 'Costela-de-Adão',
          scientificName: 'Monstera deliciosa',
          light: 'Luz Indireta Brilhante',
          waterFreqDays: 7,
          lastWatered: getRelativeDateISO(-4),
          fertilizeIntervalDays: 30,
          lastFertilizedDate: getRelativeDateISO(-14),
          status: 'Folhas grandes bem fenestradas',
          isPropagating: false,
          photo: null,
          photoHistory: [],
          geminiAdvice: null,
          checklist: { mist: true, fertilize: true, rotate: true },
          logs: [{ id: 'l-m1', date: getRelativeDateISO(-4), type: 'Nova folha', note: 'Folhagem vistosa e bem aberta.' }]
        },
        {
          id: 'plant-samambaia',
          commonName: 'Samambaia-americana',
          scientificName: 'Nephrolepis exaltata',
          light: 'Meia-Sombra',
          waterFreqDays: 3,
          lastWatered: getRelativeDateISO(-2),
          fertilizeIntervalDays: 25,
          lastFertilizedDate: getRelativeDateISO(-12),
          status: 'Frondes volumosas na estante',
          isPropagating: false,
          photo: null,
          photoHistory: [],
          geminiAdvice: null,
          checklist: { mist: true, fertilize: true, rotate: false },
          logs: [{ id: 'l-sa1', date: getRelativeDateISO(-2), type: 'Nova folha', note: 'Novas frondes crescendo bem na estante.' }]
        },
        {
          id: 'plant-ficus-tineke',
          commonName: 'Ficus Elástica Tineke',
          scientificName: "Ficus elastica 'Tineke'",
          light: 'Luz Indireta Brilhante',
          waterFreqDays: 7,
          lastWatered: getRelativeDateISO(-5),
          fertilizeIntervalDays: 30,
          lastFertilizedDate: getRelativeDateISO(-15),
          status: 'Broto apical rosado abrindo na janela',
          isPropagating: false,
          photo: null,
          photoHistory: [],
          geminiAdvice: null,
          checklist: { mist: true, fertilize: true, rotate: true },
          logs: [{ id: 'l-ft1', date: getRelativeDateISO(-3), type: 'Nova folha', note: 'Bainha vermelha no topo prestes a abrir.' }]
        },
        {
          id: 'plant-maranta-flor',
          commonName: 'Maranta-riscada',
          scientificName: "Maranta leuconeura 'Erythroneura'",
          light: 'Meia-Sombra',
          waterFreqDays: 4,
          lastWatered: getRelativeDateISO(-2),
          fertilizeIntervalDays: 30,
          lastFertilizedDate: getRelativeDateISO(-14),
          status: 'Com hastes florais lilases na janela',
          isPropagating: false,
          photo: null,
          photoHistory: [],
          geminiAdvice: null,
          checklist: { mist: true, fertilize: true, rotate: true },
          logs: [{ id: 'l-mf1', date: getRelativeDateISO(-2), type: 'Observação', note: 'Duas hastes florais delicadas abertas.' }]
        },
        {
          id: 'plant-maranta-fascinator',
          commonName: 'Maranta Tricolor',
          scientificName: "Maranta leuconeura 'Fascinator'",
          light: 'Sombra / Alta Umidade',
          waterFreqDays: 4,
          lastWatered: getRelativeDateISO(-3),
          fertilizeIntervalDays: 30,
          lastFertilizedDate: getRelativeDateISO(-16),
          status: 'Nervuras rosadas marcantes no pote preto',
          isPropagating: false,
          photo: null,
          photoHistory: [],
          geminiAdvice: null,
          checklist: { mist: true, fertilize: true, rotate: false },
          logs: [{ id: 'l-mfa1', date: getRelativeDateISO(-3), type: 'Observação', note: 'Folhagem saudável na janela.' }]
        },
        {
          id: 'plant-twister',
          commonName: 'Flor-batom Twister',
          scientificName: "Aeschynanthus radicans 'Twister'",
          light: 'Luz Indireta Brilhante',
          waterFreqDays: 5,
          lastWatered: getRelativeDateISO(-3),
          fertilizeIntervalDays: 30,
          lastFertilizedDate: getRelativeDateISO(-18),
          status: 'Ramos espiralados na cuia preta',
          isPropagating: false,
          photo: null,
          photoHistory: [],
          geminiAdvice: null,
          checklist: { mist: true, fertilize: true, rotate: true },
          logs: [{ id: 'l-tw1', date: getRelativeDateISO(-3), type: 'Nova folha', note: 'Pontas novas com folhinhas espiraladas.' }]
        },
        {
          id: 'plant-melancia-laranja',
          commonName: 'Peperômia-melancia (Cachepô Laranja)',
          scientificName: 'Peperomia argyreia',
          light: 'Luz Indireta Brilhante',
          waterFreqDays: 6,
          lastWatered: getRelativeDateISO(-3),
          fertilizeIntervalDays: 30,
          lastFertilizedDate: getRelativeDateISO(-12),
          status: 'Folhas rajadas brilhantes com casca de pinus',
          isPropagating: false,
          photo: null,
          photoHistory: [],
          geminiAdvice: null,
          checklist: { mist: false, fertilize: true, rotate: true },
          logs: [{ id: 'l-ml1', date: getRelativeDateISO(-3), type: 'Observação', note: 'Ótimo vigor no cachepô laranja.' }]
        },
        {
          id: 'plant-melancia-terracota',
          commonName: 'Peperômia-melancia (Terracota)',
          scientificName: 'Peperomia argyreia',
          light: 'Luz Indireta Brilhante',
          waterFreqDays: 6,
          lastWatered: getRelativeDateISO(-4),
          fertilizeIntervalDays: 30,
          lastFertilizedDate: getRelativeDateISO(-15),
          status: 'Pecíolos avermelhados no vaso terracota',
          isPropagating: false,
          photo: null,
          photoHistory: [],
          geminiAdvice: null,
          checklist: { mist: false, fertilize: true, rotate: true },
          logs: [{ id: 'l-mt1', date: getRelativeDateISO(-4), type: 'Nova folha', note: 'Folhas centrais novas surgindo.' }]
        },
        {
          id: 'plant-peperomia-melancia',
          commonName: 'Peperômia-melancia (Muda)',
          scientificName: 'Peperomia argyreia',
          light: 'Luz Indireta Brilhante',
          waterFreqDays: 6,
          lastWatered: getRelativeDateISO(-3),
          fertilizeIntervalDays: 30,
          lastFertilizedDate: getRelativeDateISO(-10),
          status: 'Muda em recuperação na cuia baixa',
          isPropagating: true,
          photo: null,
          photoHistory: [],
          geminiAdvice: null,
          checklist: { mist: false, fertilize: true, rotate: false },
          logs: [{ id: 'l-pm1', date: getRelativeDateISO(-10), type: 'Transplante', note: 'Replantada na cuia baixa de terracota.' }]
        },
        {
          id: 'plant-peperomia-estante',
          commonName: 'Peperômia-escandente (Estante)',
          scientificName: 'Peperomia scandens variegata',
          light: 'Meia-Sombra',
          waterFreqDays: 6,
          lastWatered: getRelativeDateISO(-3),
          fertilizeIntervalDays: 30,
          lastFertilizedDate: getRelativeDateISO(-14),
          status: 'Muda jovem no vaso cilíndrico terracota',
          isPropagating: true,
          photo: null,
          photoHistory: [],
          geminiAdvice: null,
          checklist: { mist: false, fertilize: true, rotate: true },
          logs: [{ id: 'l-pe2', date: getRelativeDateISO(-3), type: 'Nova folha', note: 'Crescimento vertical firme.' }]
        },
        {
          id: 'plant-pendente',
          commonName: 'Peperômia Pendente',
          scientificName: 'Peperomia scandens variegata',
          light: 'Luz Indireta Brilhante',
          waterFreqDays: 5,
          lastWatered: getRelativeDateISO(-2),
          fertilizeIntervalDays: 30,
          lastFertilizedDate: getRelativeDateISO(-15),
          status: 'Cuia suspensa com ramos cheios',
          isPropagating: false,
          photo: null,
          photoHistory: [],
          geminiAdvice: null,
          checklist: { mist: true, fertilize: true, rotate: false },
          logs: [{ id: 'l-pe1', date: getRelativeDateISO(-5), type: 'Nova folha', note: 'Ramos cascateando com ótimo volume.' }]
        },
        {
          id: 'plant-peperomia-scandens',
          commonName: 'Peperômia Variegata (Janela)',
          scientificName: 'Peperomia scandens',
          light: 'Luz Indireta Brilhante',
          waterFreqDays: 5,
          lastWatered: getRelativeDateISO(-2),
          fertilizeIntervalDays: 30,
          lastFertilizedDate: getRelativeDateISO(-15),
          status: 'Ramos bem ramificados na janela',
          isPropagating: false,
          photo: null,
          photoHistory: [],
          geminiAdvice: null,
          checklist: { mist: true, fertilize: true, rotate: true },
          logs: [{ id: 'l-ps1', date: getRelativeDateISO(-2), type: 'Nova folha', note: 'Pontas novas com ótimo vigor.' }]
        },
        {
          id: 'plant-peperomia-tricolor',
          commonName: 'Peperômia Tricolor',
          scientificName: "Peperomia clusiifolia 'Jelly'",
          light: 'Luz Indireta Brilhante',
          waterFreqDays: 6,
          lastWatered: getRelativeDateISO(-4),
          fertilizeIntervalDays: 30,
          lastFertilizedDate: getRelativeDateISO(-18),
          status: 'Bordas rosadas e creme intensas',
          isPropagating: false,
          photo: null,
          photoHistory: [],
          geminiAdvice: null,
          checklist: { mist: false, fertilize: true, rotate: true },
          logs: [{ id: 'l-pt1', date: getRelativeDateISO(-4), type: 'Nova folha', note: 'Folhas jovens bem coloridas no topo.' }]
        },
        {
          id: 'plant-pimenta',
          commonName: 'Pimenteira Ornamental',
          scientificName: 'Capsicum annuum',
          light: 'Luz Indireta Brilhante',
          waterFreqDays: 3,
          lastWatered: getRelativeDateISO(-3),
          fertilizeIntervalDays: 20,
          lastFertilizedDate: getRelativeDateISO(-12),
          status: 'Carregada de frutos — atenção à rega',
          isPropagating: false,
          photo: null,
          photoHistory: [],
          geminiAdvice: null,
          checklist: { mist: false, fertilize: true, rotate: true },
          logs: [{ id: 'l-pi1', date: getRelativeDateISO(-12), type: 'Adubação', note: 'Reforço para frutificação.' }]
        },
        {
          id: 'plant-lanca',
          commonName: 'Lança-de-São-Jorge',
          scientificName: 'Dracaena angolensis',
          light: 'Meia-Sombra',
          waterFreqDays: 14,
          lastWatered: getRelativeDateISO(-8),
          fertilizeIntervalDays: 45,
          lastFertilizedDate: getRelativeDateISO(-20),
          status: 'Hastes firmes no vaso de terracota',
          isPropagating: false,
          photo: null,
          photoHistory: [],
          geminiAdvice: null,
          checklist: { mist: false, fertilize: true, rotate: true },
          logs: [{ id: 'l-la1', date: getRelativeDateISO(-8), type: 'Observação', note: 'Brotação central saudável.' }]
        },
        {
          id: 'plant-dieffenbachia',
          commonName: 'Comigo-ninguém-pode',
          scientificName: 'Dieffenbachia seguine',
          light: 'Meia-Sombra',
          waterFreqDays: 6,
          lastWatered: getRelativeDateISO(-3),
          fertilizeIntervalDays: 30,
          lastFertilizedDate: getRelativeDateISO(-16),
          status: 'Folhas manchadas no cachepô verde',
          isPropagating: false,
          photo: null,
          photoHistory: [],
          geminiAdvice: null,
          checklist: { mist: true, fertilize: true, rotate: true },
          logs: [{ id: 'l-di1', date: getRelativeDateISO(-6), type: 'Nova folha', note: 'Nova folha apical abrindo.' }]
        },
        {
          id: 'plant-anthurium',
          commonName: 'Antúrio Roxo',
          scientificName: 'Anthurium andraeanum',
          light: 'Luz Indireta Brilhante',
          waterFreqDays: 5,
          lastWatered: getRelativeDateISO(-2),
          fertilizeIntervalDays: 30,
          lastFertilizedDate: getRelativeDateISO(-11),
          status: 'Três flores arroxeadas no vaso branco',
          isPropagating: false,
          photo: null,
          photoHistory: [],
          geminiAdvice: null,
          checklist: { mist: true, fertilize: true, rotate: true },
          logs: [{ id: 'l-an1', date: getRelativeDateISO(-11), type: 'Adubação', note: 'Adubação para floração.' }]
        },
        {
          id: 'plant-maranta-kokedama',
          commonName: 'Maranta-pavão (Kokedama)',
          scientificName: 'Goeppertia makoyana',
          light: 'Sombra / Alta Umidade',
          waterFreqDays: 3,
          lastWatered: getRelativeDateISO(-2),
          fertilizeIntervalDays: 25,
          lastFertilizedDate: getRelativeDateISO(-14),
          status: 'Cultivada em Kokedama na janela',
          isPropagating: false,
          photo: null,
          photoHistory: [],
          geminiAdvice: null,
          checklist: { mist: true, fertilize: true, rotate: true },
          logs: [{ id: 'l-mk1', date: getRelativeDateISO(-2), type: 'Observação', note: 'Imersão da Kokedama realizada.' }]
        },
        {
          id: 'plant-gymnocalycium',
          commonName: 'Cacto-estrela',
          scientificName: 'Gymnocalycium mihanovichii',
          light: 'Luz Indireta Brilhante',
          waterFreqDays: 15,
          lastWatered: getRelativeDateISO(-9),
          fertilizeIntervalDays: 60,
          lastFertilizedDate: getRelativeDateISO(-25),
          status: 'Mini cachepô branco canelado na janela',
          isPropagating: false,
          photo: null,
          photoHistory: [],
          geminiAdvice: null,
          checklist: { mist: false, fertilize: true, rotate: true },
          logs: [{ id: 'l-gy1', date: getRelativeDateISO(-9), type: 'Observação', note: 'Costelas firmes e bem hidratadas.' }]
        },
        {
          id: 'plant-opuntia',
          commonName: 'Cacto Orelha-de-Coelho',
          scientificName: 'Opuntia microdasys',
          light: 'Luz Indireta Brilhante',
          waterFreqDays: 15,
          lastWatered: getRelativeDateISO(-9),
          fertilizeIntervalDays: 60,
          lastFertilizedDate: getRelativeDateISO(-25),
          status: 'Brotações novas no mini cachepô terracota',
          isPropagating: false,
          photo: null,
          photoHistory: [],
          geminiAdvice: null,
          checklist: { mist: false, fertilize: true, rotate: true },
          logs: [{ id: 'l-op1', date: getRelativeDateISO(-9), type: 'Nova folha', note: 'Novas palmas alongadas brotando.' }]
        }
      ];
    }

    function getInitialSeedPots() {
      return [
        { id: 'pot-begonia-verde', name: 'Cachepô Verde-Musgo c/ Pés Madeira (Aparador)', material: 'Cerâmica / Terracota', diameterTop: 18, height: 18, diameterBottom: 17, color: 'Verde-musgo', hasDrainage: false, plantId: 'plant-begonia-maculata' },
        { id: 'pot-monstera', name: 'Vaso Alto Terracota + Prato', material: 'Cerâmica / Terracota', diameterTop: 30, height: 36, diameterBottom: 24, color: 'Terracota', hasDrainage: true, plantId: 'plant-monstera' },
        { id: 'pot-samambaia', name: 'Pote Cultivo Preto (Estante)', material: 'Plástico / Polietileno', diameterTop: 22, height: 15, diameterBottom: 15, color: 'Preto', hasDrainage: true, plantId: 'plant-samambaia' },
        { id: 'pot-ficus', name: 'Vaso Cônico Terracota (Janela)', material: 'Cerâmica / Terracota', diameterTop: 18, height: 18, diameterBottom: 12, color: 'Terracota', hasDrainage: true, plantId: 'plant-ficus-tineke' },
        { id: 'pot-maranta-flor', name: 'Pote Cultivo Marrom', material: 'Plástico / Polietileno', diameterTop: 16, height: 14, diameterBottom: 12, color: 'Marrom escuro', hasDrainage: true, plantId: 'plant-maranta-flor' },
        { id: 'pot-maranta-fascinator', name: 'Pote Cultivo Preto (Janela)', material: 'Plástico / Polietileno', diameterTop: 15, height: 13, diameterBottom: 11, color: 'Preto', hasDrainage: true, plantId: 'plant-maranta-fascinator' },
        { id: 'pot-twister', name: 'Cuia Arredondada Preta Fosca', material: 'Plástico / Polietileno', diameterTop: 20, height: 14, diameterBottom: 12, color: 'Preto fosco', hasDrainage: false, plantId: 'plant-twister' },
        { id: 'pot-melancia-laranja', name: 'Cachepô Redondo Laranja Liso', material: 'Plástico / Polietileno', diameterTop: 15, height: 12, diameterBottom: 10, color: 'Laranja terracota', hasDrainage: false, plantId: 'plant-melancia-laranja' },
        { id: 'pot-melancia-terracota', name: 'Vaso Terracota Pátina + Prato', material: 'Cerâmica / Terracota', diameterTop: 17, height: 15, diameterBottom: 12, color: 'Terracota', hasDrainage: true, plantId: 'plant-melancia-terracota' },
        { id: 'pot-cuia-terracota', name: 'Cuia Baixa Terracota + Prato', material: 'Cerâmica / Terracota', diameterTop: 18, height: 12, diameterBottom: 13, color: 'Terracota', hasDrainage: true, plantId: 'plant-peperomia-melancia' },
        { id: 'pot-estante-terracota', name: 'Vaso Cilíndrico Terracota + Prato', material: 'Cerâmica / Terracota', diameterTop: 16, height: 16, diameterBottom: 13, color: 'Terracota', hasDrainage: true, plantId: 'plant-peperomia-estante' },
        { id: 'pot-cuia-suspensa', name: 'Cuia Suspensa Preta', material: 'Plástico / Polietileno', diameterTop: 24, height: 13, diameterBottom: 16, color: 'Preto', hasDrainage: true, plantId: 'plant-pendente' },
        { id: 'pot-vaso-marrom', name: 'Vaso Pequeno Terracota/Marrom', material: 'Plástico / Polietileno', diameterTop: 14, height: 12, diameterBottom: 10, color: 'Marrom', hasDrainage: true, plantId: 'plant-peperomia-scandens' },
        { id: 'pot-pote-preto', name: 'Pote Cultivo Preto', material: 'Plástico / Polietileno', diameterTop: 15, height: 13, diameterBottom: 11, color: 'Preto', hasDrainage: true, plantId: 'plant-peperomia-tricolor' },
        { id: 'pot-facetado-cinza', name: 'Vaso Geométrico Cinza', material: 'Plástico / Polietileno', diameterTop: 17, height: 16, diameterBottom: 12, color: 'Cinza fosco', hasDrainage: true, plantId: 'plant-pimenta' },
        { id: 'pot-terracota-rustico', name: 'Vaso Cônico Terracota Rústico', material: 'Cerâmica / Terracota', diameterTop: 16, height: 15, diameterBottom: 11, color: 'Terracota pátina', hasDrainage: true, plantId: 'plant-lanca' },
        { id: 'pot-cachepo-verde-pes', name: 'Cachepô Verde c/ Pés Madeira', material: 'Cerâmica / Terracota', diameterTop: 18, height: 18, diameterBottom: 17, color: 'Verde-musgo', hasDrainage: false, plantId: 'plant-dieffenbachia' },
        { id: 'pot-branco-arredondado', name: 'Cachepô Redondo Branco', material: 'Cerâmica / Terracota', diameterTop: 17, height: 15, diameterBottom: 13, color: 'Branco fosco', hasDrainage: false, plantId: 'plant-anthurium' },
        { id: 'pot-kokedama', name: 'Kokedama Fibra de Coco', material: 'Kokedama (Fibra de Coco)', diameterTop: 16, height: 15, diameterBottom: 14, color: 'Natural', hasDrainage: true, plantId: 'plant-maranta-kokedama' },
        { id: 'pot-mini-branco', name: 'Mini Cachepô Canelado Branco', material: 'Cerâmica / Terracota', diameterTop: 9, height: 9, diameterBottom: 7, color: 'Branco fosco', hasDrainage: false, plantId: 'plant-gymnocalycium' },
        { id: 'pot-mini-terracota', name: 'Mini Cachepô Canelado Terracota', material: 'Cerâmica / Terracota', diameterTop: 9, height: 9, diameterBottom: 7, color: 'Terracota fosco', hasDrainage: false, plantId: 'plant-opuntia' }
      ];
    }

    function saveState() {
      saveToIndexedDB({ plants: state.plants, pots: state.pots });
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state.plants));
        localStorage.setItem(POTS_STORAGE_KEY, JSON.stringify(state.pots));
      } catch (e) {}
    }

    function mergeSavedDataWithSeeds(savedPlants, savedPots) {
      const seedPlants = getInitialSeedPlants();
      const seedPots = getInitialSeedPots();

      const mergedPlants = Array.isArray(savedPlants) && savedPlants.length > 0 ? [...savedPlants] : [...seedPlants];
      seedPlants.forEach(sp => {
        if (!mergedPlants.some(p => p.id === sp.id)) {
          mergedPlants.push(sp);
        }
      });

      const mergedPots = Array.isArray(savedPots) && savedPots.length > 0 ? [...savedPots] : [...seedPots];
      seedPots.forEach(spot => {
        if (!mergedPots.some(p => p.id === spot.id)) {
          mergedPots.push(spot);
        }
      });

      return { plants: mergedPlants, pots: mergedPots };
    }

    async function loadState() {
      const idbSnapshot = await loadFromIndexedDB();
      if (idbSnapshot && Array.isArray(idbSnapshot.plants) && idbSnapshot.plants.length > 0) {
        const merged = mergeSavedDataWithSeeds(idbSnapshot.plants, idbSnapshot.pots);
        state.plants = merged.plants;
        state.pots = merged.pots;
        saveState();
        return;
      }

      let recoveredPlants = null;
      let recoveredPots = null;

      try {
        recoveredPlants = JSON.parse(localStorage.getItem(STORAGE_KEY) || 'null');
        recoveredPots = JSON.parse(localStorage.getItem(POTS_STORAGE_KEY) || 'null');
      } catch (e) {}

      const merged = mergeSavedDataWithSeeds(recoveredPlants, recoveredPots);
      state.plants = merged.plants;
      state.pots = merged.pots;
      saveState();
    }

    // =========================================================================
    // GALERIA GUIADA POR PLANTA (ABRE DIRETO A FOTOTECA NO IPHONE)
    // =========================================================================
    function openGalleryWizardModal() {
      renderGalleryWizardList();
      document.getElementById('batch-match-modal').classList.remove('hidden');
      refreshIcons();
    }

    function renderGalleryWizardList() {
      const container = document.getElementById('batch-match-list');
      const withRealPhotoCount = state.plants.filter(p => Boolean(p.photo)).length;
      const progressEl = document.getElementById('gallery-wizard-progress');
      if (progressEl) {
        progressEl.textContent = `${withRealPhotoCount} de ${state.plants.length} com foto da galeria`;
      }

      container.innerHTML = state.plants.map(plant => {
        const linkedPot = state.pots.find(pot => pot.plantId === plant.id);
        const thumb = plant.photo
          ? `<img src="${plant.photo}" alt="${plant.commonName}" class="w-12 h-12 rounded-full object-cover border border-cream-200 shrink-0" />`
          : `<div class="w-12 h-12 rounded-full overflow-hidden border border-cream-200 shrink-0">${getDefaultBotanicalPortrait(plant)}</div>`;

        return `
          <div class="flex items-center justify-between gap-3 p-3 bg-cream-50 border border-cream-200 rounded-[3px]">
            <div class="flex items-center gap-3 min-w-0">
              ${thumb}
              <div class="min-w-0">
                <p class="text-xs sm:text-sm font-semibold text-moss-900 truncate">${plant.commonName}</p>
                <p class="text-[11px] text-stone-500 truncate">${linkedPot ? linkedPot.name : (plant.scientificName || '')}</p>
              </div>
            </div>

            <label class="shrink-0 inline-flex items-center gap-1.5 text-xs font-medium px-3 py-1.5 rounded-[3px] cursor-pointer transition-colors ${
              plant.photo
                ? 'bg-sage-100 text-moss-900 hover:bg-moss-900 hover:text-white'
                : 'bg-moss-900 text-white hover:bg-moss-800'
            }">
              <i data-lucide="image" class="w-3.5 h-3.5"></i>
              <span>${plant.photo ? 'Trocar' : 'Galeria'}</span>
              <input
                type="file"
                accept="image/jpeg,image/png,image/webp,image/heic,image/heif,image/*"
                class="hidden"
                onchange="handleSingleWizardGalleryPick(event, '${plant.id}')"
              />
            </label>
          </div>
        `;
      }).join('');

      refreshIcons();
    }

    async function handleSingleWizardGalleryPick(event, plantId) {
      const file = event.target.files[0];
      if (!file) return;
      try {
        const base64 = await processImageFile(file);
        const plant = state.plants.find(p => p.id === plantId);
        if (plant) {
          addPhotoToPlantHistory(plant, base64, 'Foto da galeria');
          saveState();
          renderPlantsGrid();
          renderGalleryWizardList();
          showToast(`Foto de ${plant.commonName} salva!`);
        }
      } catch (err) {
        showToast(err.message || 'Erro ao carregar foto.', 'error');
      } finally {
        event.target.value = '';
      }
    }

    function closeBatchMatchModal() {
      document.getElementById('batch-match-modal').classList.add('hidden');
    }

    // =========================================================================
    // NAVEGAÇÃO ENTRE ABAS & RETORNO À PÁGINA PRINCIPAL
    // =========================================================================
    function goToHome() {
      resetFilters();
      switchMainTab('plants');
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function switchMainTab(tab) {
      state.activeTab = tab;
      const plantsView = document.getElementById('view-plants');
      const potsView = document.getElementById('view-pots');
      const btnPlants = document.getElementById('tab-btn-plants');
      const btnPots = document.getElementById('tab-btn-pots');
      const headerLabel = document.getElementById('header-primary-action-label');
      const batchBtn = document.getElementById('btn-batch-photos');

      if (tab === 'pots') {
        plantsView.classList.add('hidden');
        potsView.classList.remove('hidden');
        btnPots.className = 'py-2.5 text-xs font-semibold border-b-2 border-moss-900 text-moss-900 inline-flex items-center gap-1.5 transition-colors cursor-pointer';
        btnPlants.className = 'py-2.5 text-xs font-medium border-b-2 border-transparent text-stone-500 hover:text-moss-900 inline-flex items-center gap-1.5 transition-colors cursor-pointer';
        if (headerLabel) headerLabel.textContent = 'Novo Vaso';
        if (batchBtn) batchBtn.classList.add('hidden');
        renderPotsGrid();
      } else {
        potsView.classList.add('hidden');
        plantsView.classList.remove('hidden');
        btnPlants.className = 'py-2.5 text-xs font-semibold border-b-2 border-moss-900 text-moss-900 inline-flex items-center gap-1.5 transition-colors cursor-pointer';
        btnPots.className = 'py-2.5 text-xs font-medium border-b-2 border-transparent text-stone-500 hover:text-moss-900 inline-flex items-center gap-1.5 transition-colors cursor-pointer';
        if (headerLabel) headerLabel.textContent = 'Nova Planta';
        if (batchBtn) batchBtn.classList.remove('hidden');
        renderPlantsGrid();
      }
      refreshIcons();
    }

    function handleHeaderPrimaryAction() {
      if (state.activeTab === 'pots') openPotModal();
      else openAddPlantModal();
    }

    function calculatePotVolumeLiters(dTop, height, dBottom) {
      const r1 = (Number(dTop) || 0) / 2;
      const h = Number(height) || 0;
      const r2 = dBottom ? (Number(dBottom) / 2) : r1 * 0.82;
      if (r1 <= 0 || h <= 0) return 0;
      const volumeCm3 = (Math.PI * h / 3) * (r1 * r1 + r1 * r2 + r2 * r2);
      return Number((volumeCm3 / 1000).toFixed(1));
    }

    function updatePotLiveVolume() {
      const dTop = document.getElementById('pot-diameter-top').value;
      const h = document.getElementById('pot-height').value;
      const dBottom = document.getElementById('pot-diameter-bottom').value;
      const liters = calculatePotVolumeLiters(dTop, h, dBottom);
      document.getElementById('pot-live-volume').textContent = `~${liters} L`;
    }

    function setPotAvailabilityFilter(filter) {
      state.potAvailabilityFilter = filter;
      document.querySelectorAll('.pot-filter-btn').forEach(btn => {
        const active = btn.dataset.potFilter === filter;
        btn.className = active
          ? 'pot-filter-btn px-3 py-1.5 rounded-[3px] text-xs font-medium bg-moss-900 text-white cursor-pointer'
          : 'pot-filter-btn px-3 py-1.5 rounded-[3px] text-xs font-medium text-stone-600 hover:bg-cream-100 cursor-pointer';
      });
      renderPotsGrid();
    }

    function renderPotsGrid() {
      const total = state.pots.length;
      const usedPots = state.pots.filter(p => p.plantId && state.plants.some(pl => pl.id === p.plantId));
      const freeCount = total - usedPots.length;

      document.getElementById('pot-stat-total').textContent = total;
      document.getElementById('pot-stat-free').textContent = freeCount;
      document.getElementById('pot-stat-used').textContent = usedPots.length;
      document.getElementById('tab-count-pots').textContent = total;

      const grid = document.getElementById('pots-grid');
      const emptyState = document.getElementById('pots-empty-state');
      const q = state.searchQuery.trim().toLowerCase();

      const filtered = state.pots.filter(pot => {
        const linkedPlant = state.plants.find(pl => pl.id === pot.plantId);
        const isUsed = Boolean(linkedPlant);
        const matchesAvail =
          state.potAvailabilityFilter === 'all' ||
          (state.potAvailabilityFilter === 'free' && !isUsed) ||
          (state.potAvailabilityFilter === 'used' && isUsed);
        const matchesQuery = !q ||
          pot.name.toLowerCase().includes(q) ||
          pot.material.toLowerCase().includes(q) ||
          (linkedPlant && linkedPlant.commonName.toLowerCase().includes(q));
        return matchesAvail && matchesQuery;
      });

      if (filtered.length === 0) {
        grid.innerHTML = '';
        emptyState.classList.remove('hidden');
        return;
      }

      emptyState.classList.add('hidden');

      grid.innerHTML = filtered.map(pot => {
        const linkedPlant = state.plants.find(pl => pl.id === pot.plantId);
        const liters = calculatePotVolumeLiters(pot.diameterTop, pot.height, pot.diameterBottom);

        return `
          <article class="transition-all duration-200 hover:-translate-y-0.5 hover:shadow-md bg-white rounded-[3px] border border-cream-200 hover:border-moss-900/50 p-4 sm:p-5 flex flex-col justify-between space-y-4">
            <div class="space-y-3">
              <div class="flex items-start justify-between gap-2">
                <span class="text-[11px] font-medium px-2 py-0.5 rounded-[3px] ${
                  linkedPlant ? 'bg-cream-100 text-stone-600' : 'bg-sage-100 text-moss-900'
                }">
                  ${linkedPlant ? 'Em uso' : 'Disponível'}
                </span>
                <div class="flex items-center gap-1">
                  <button type="button" onclick="openPotModal('${pot.id}')" class="p-1 text-stone-400 hover:text-moss-900 cursor-pointer">
                    <i data-lucide="pencil" class="w-3.5 h-3.5"></i>
                  </button>
                  <button type="button" onclick="confirmDeletePot('${pot.id}')" class="p-1 text-stone-400 hover:text-terracotta-600 cursor-pointer">
                    <i data-lucide="trash-2" class="w-3.5 h-3.5"></i>
                  </button>
                </div>
              </div>

              <div>
                <h3 class="font-display text-base font-bold text-moss-900 leading-snug">${pot.name}</h3>
                <p class="text-xs text-stone-500 mt-0.5">${pot.material}${pot.color ? ` • ${pot.color}` : ''}</p>
              </div>

              <div class="flex items-center justify-between text-xs bg-cream-50 border border-cream-200/80 px-3 py-2 rounded-[3px]">
                <span class="text-stone-600">Boca <strong>${pot.diameterTop}cm</strong> × Alt. <strong>${pot.height}cm</strong></span>
                <span class="font-semibold text-sage-600">~${liters} L</span>
              </div>
            </div>

            <div class="pt-3 border-t border-cream-100 flex items-center justify-between text-xs">
              ${linkedPlant ? `
                <button type="button" onclick="openPlantDetailModal('${linkedPlant.id}')" class="text-moss-900 font-medium hover:underline inline-flex items-center gap-1 cursor-pointer truncate">
                  <span class="truncate">${linkedPlant.commonName}</span>
                  <i data-lucide="arrow-up-right" class="w-3.5 h-3.5 shrink-0"></i>
                </button>
              ` : `
                <span class="text-stone-400">Livre para replantio</span>
              `}
              <span class="text-[11px] text-stone-400 shrink-0">${pot.hasDrainage ? 'Com furo' : 'Cachepô'}</span>
            </div>
          </article>
        `;
      }).join('');

      refreshIcons();
    }

    function openPotModal(potId = null) {
      const form = document.getElementById('pot-form');
      if (form) form.reset();

      const plantSelect = document.getElementById('pot-plant-id');
      plantSelect.innerHTML = `<option value="">Disponível (Vazio)</option>` +
        state.plants.map(p => `<option value="${p.id}">${p.commonName}</option>`).join('');

      if (potId) {
        const pot = state.pots.find(p => p.id === potId);
        if (!pot) return;
        document.getElementById('edit-pot-id').value = pot.id;
        document.getElementById('pot-modal-title').textContent = 'Editar Vaso';
        document.getElementById('pot-name').value = pot.name;
        document.getElementById('pot-material').value = pot.material;
        document.getElementById('pot-diameter-top').value = pot.diameterTop;
        document.getElementById('pot-height').value = pot.height;
        document.getElementById('pot-diameter-bottom').value = pot.diameterBottom || '';
        document.getElementById('pot-color').value = pot.color || '';
        document.getElementById('pot-drainage').checked = Boolean(pot.hasDrainage);
        plantSelect.value = pot.plantId || '';
      } else {
        document.getElementById('edit-pot-id').value = '';
        document.getElementById('pot-modal-title').textContent = 'Registrar Vaso';
        document.getElementById('pot-drainage').checked = true;
      }

      updatePotLiveVolume();
      document.getElementById('pot-modal').classList.remove('hidden');
      document.body.style.overflow = 'hidden';
      refreshIcons();
    }

    function closePotModal() {
      document.getElementById('pot-modal').classList.add('hidden');
      document.body.style.overflow = '';
    }

    function handleSavePotForm(event) {
      event.preventDefault();
      const editId = document.getElementById('edit-pot-id').value;
      const name = document.getElementById('pot-name').value.trim();
      const material = document.getElementById('pot-material').value;
      const diameterTop = parseFloat(document.getElementById('pot-diameter-top').value) || 15;
      const height = parseFloat(document.getElementById('pot-height').value) || 15;
      const diameterBottomRaw = document.getElementById('pot-diameter-bottom').value;
      const diameterBottom = diameterBottomRaw ? parseFloat(diameterBottomRaw) : null;
      const color = document.getElementById('pot-color').value.trim();
      const hasDrainage = document.getElementById('pot-drainage').checked;
      const plantId = document.getElementById('pot-plant-id').value || '';

      if (plantId) {
        state.pots.forEach(p => {
          if (p.id !== editId && p.plantId === plantId) p.plantId = '';
        });
      }

      if (editId) {
        const pot = state.pots.find(p => p.id === editId);
        if (pot) Object.assign(pot, { name, material, diameterTop, height, diameterBottom, color, hasDrainage, plantId });
        showToast('Vaso atualizado.');
      } else {
        state.pots.unshift({
          id: 'pot-' + Date.now(),
          name, material, diameterTop, height, diameterBottom, color, hasDrainage, plantId
        });
        showToast('Vaso registrado.');
      }

      saveState();
      closePotModal();
      renderPotsGrid();
      updateDashboardStats();
    }

    function confirmDeletePot(potId) {
      const pot = state.pots.find(p => p.id === potId);
      if (!pot) return;
      openConfirmModal(`Excluir ${pot.name}?`, 'Este vaso será removido.', () => {
        state.pots = state.pots.filter(p => p.id !== potId);
        saveState();
        renderPotsGrid();
        updateDashboardStats();
        showToast('Vaso removido.');
      });
    }

    // =========================================================================
    // CONFIGURAÇÃO GEMINI
    // =========================================================================
    function openApiSettingsModal() {
      document.getElementById('gemini-api-key-input').value = localStorage.getItem(GEMINI_KEY_STORAGE) || '';
      document.getElementById('api-settings-modal').classList.remove('hidden');
      refreshIcons();
    }

    function closeApiSettingsModal() {
      document.getElementById('api-settings-modal').classList.add('hidden');
    }

    function saveGeminiApiKey() {
      const val = document.getElementById('gemini-api-key-input').value.trim();
      if (val) {
        localStorage.setItem(GEMINI_KEY_STORAGE, val);
        showToast('Chave Gemini salva.');
      } else {
        localStorage.removeItem(GEMINI_KEY_STORAGE);
        showToast('Chave removida.');
      }
      closeApiSettingsModal();
    }

    function clearGeminiApiKey() {
      document.getElementById('gemini-api-key-input').value = '';
      localStorage.removeItem(GEMINI_KEY_STORAGE);
      showToast('Chave removida.');
    }

    // =========================================================================
    // RESUMO & CARDS LIMPOS DAS PLANTAS
    // =========================================================================
    function updateDashboardStats() {
      const total = state.plants.length;
      const needsWaterCount = state.plants.filter(p => getWaterStatus(p).needsWater).length;
      const needsFertilizeCount = state.plants.filter(p => getFertilizeStatus(p).needsFertilize).length;
      const propagatingCount = state.plants.filter(p => p.isPropagating).length;

      document.getElementById('stat-total').textContent = total;
      document.getElementById('stat-water').textContent = needsWaterCount;
      document.getElementById('stat-fertilize').textContent = needsFertilizeCount;
      document.getElementById('stat-propagation').textContent = propagatingCount;
      document.getElementById('tab-count-plants').textContent = total;
      document.getElementById('tab-count-pots').textContent = state.pots.length;
    }

    function renderPlantsGrid() {
      updateDashboardStats();

      const grid = document.getElementById('plants-grid');
      const emptyState = document.getElementById('empty-state');
      const q = state.searchQuery.trim().toLowerCase();

      const filtered = state.plants.filter(plant => {
        const linkedPot = state.pots.find(pot => pot.plantId === plant.id);
        const matchesQuery = !q ||
          plant.commonName.toLowerCase().includes(q) ||
          (plant.scientificName && plant.scientificName.toLowerCase().includes(q)) ||
          (linkedPot && linkedPot.name.toLowerCase().includes(q));

        const water = getWaterStatus(plant);
        const fert = getFertilizeStatus(plant);
        const matchesStatus =
          state.statusFilter === 'all' ||
          (state.statusFilter === 'needs-water' && water.needsWater) ||
          (state.statusFilter === 'needs-fertilize' && fert.needsFertilize) ||
          (state.statusFilter === 'propagating' && plant.isPropagating);

        return matchesQuery && matchesStatus;
      });

      if (filtered.length === 0) {
        grid.innerHTML = '';
        emptyState.classList.remove('hidden');
        return;
      }

      emptyState.classList.add('hidden');

      grid.innerHTML = filtered.map(plant => {
        const water = getWaterStatus(plant);
        const fert = getFertilizeStatus(plant);
        const linkedPot = state.pots.find(pot => pot.plantId === plant.id);

        const avatarInner = plant.photo
          ? `<img src="${plant.photo}" alt="${plant.commonName}" class="w-full h-full object-cover" />`
          : `<div class="w-full h-full">${getDefaultBotanicalPortrait(plant)}</div>`;

        return `
          <article
            onclick="openPlantDetailModal('${plant.id}')"
            class="transition-all duration-200 hover:-translate-y-0.5 hover:shadow-md group bg-white rounded-[3px] border border-cream-200 hover:border-moss-900/50 p-4 sm:p-5 flex flex-col justify-between gap-4 cursor-pointer"
          >
            <!-- Cabeçalho do Card: Foto Circular + Nome + Vaso -->
            <div class="flex items-center gap-3.5 min-w-0">
              <div
                onclick="triggerQuickCardPhoto(event, '${plant.id}')"
                title="Clique para abrir a galeria de fotos"
                class="group/avatar relative w-16 h-16 rounded-full bg-sage-50 border border-cream-200 overflow-hidden shrink-0 cursor-pointer"
              >
                ${avatarInner}
                <div class="absolute inset-0 bg-moss-900/60 opacity-0 group-hover/avatar:opacity-100 transition-opacity flex items-center justify-center text-white">
                  <i data-lucide="image" class="w-4 h-4"></i>
                </div>
              </div>

              <div class="min-w-0 flex-1">
                <div class="flex items-center gap-1.5">
                  <h3 class="font-display text-base font-bold text-moss-900 group-hover:text-sage-600 transition-colors truncate">
                    ${plant.commonName}
                  </h3>
                  ${plant.isPropagating ? `<span class="w-2 h-2 rounded-full bg-sage-500 shrink-0" title="Muda / Propagação"></span>` : ''}
                </div>
                <p class="text-xs italic text-stone-400 truncate mt-0.5">${plant.scientificName || ''}</p>
                ${linkedPot ? `
                  <p class="text-[11px] text-stone-500 truncate mt-1">
                    ${linkedPot.name} • ${linkedPot.diameterTop}×${linkedPot.height}cm
                  </p>
                ` : ''}
              </div>
            </div>

            <!-- Barra Limpa de Rega & Adubação -->
            <div class="space-y-2.5">
              <div class="flex items-center justify-between text-xs">
                <span class="text-stone-500">Rega • <strong class="${water.needsWater ? 'text-terracotta-600' : 'text-stone-700'}">${water.label}</strong></span>
                <span class="text-stone-500">Adubo • <span class="${fert.textClass}">${fert.label}</span></span>
              </div>
              <div class="w-full h-1 bg-cream-100 overflow-hidden rounded-full">
                <div class="h-full ${water.barColor} transition-all duration-300" style="width: ${water.progressPct}%"></div>
              </div>
            </div>

            <!-- Rodapé Discreto com Ações Rápidas -->
            <div class="pt-3 border-t border-cream-100 flex items-center justify-between gap-2">
              <span class="text-[11px] text-stone-400 truncate">${plant.status || ''}</span>

              <div class="flex items-center gap-1.5 shrink-0">
                <button
                  type="button"
                  onclick="quickFertilizePlant(event, '${plant.id}')"
                  class="text-xs font-medium px-2.5 py-1 rounded-[3px] transition-colors cursor-pointer ${
                    fert.needsFertilize
                      ? 'bg-amber-600 hover:bg-amber-700 text-white'
                      : 'bg-cream-50 hover:bg-cream-100 text-stone-600 border border-cream-200'
                  }"
                >
                  Adubar
                </button>

                <button
                  type="button"
                  onclick="quickWaterPlant(event, '${plant.id}')"
                  class="text-xs font-medium px-2.5 py-1 rounded-[3px] transition-colors cursor-pointer ${
                    water.needsWater
                      ? 'bg-terracotta-500 hover:bg-terracotta-600 text-white'
                      : 'bg-moss-900 hover:bg-moss-800 text-white'
                  }"
                >
                  Regar
                </button>
              </div>
            </div>
          </article>
        `;
      }).join('');

      refreshIcons();
    }

    // =========================================================================
    // AÇÕES RÁPIDAS & UPLOAD DE FOTOS
    // =========================================================================
    function addPhotoToPlantHistory(plant, dataUrl, caption = 'Atualização fotográfica') {
      if (!Array.isArray(plant.photoHistory)) plant.photoHistory = [];
      plant.photoHistory.unshift({
        id: 'ph-' + Date.now() + '-' + Math.floor(Math.random() * 1000),
        date: getRelativeDateISO(0),
        caption,
        dataUrl
      });
      plant.photo = dataUrl;
    }

    function triggerQuickCardPhoto(event, plantId) {
      event.stopPropagation();
      state.pendingCardPhotoPlantId = plantId;
      const input = document.getElementById('quick-card-photo-input');
      input.value = '';
      input.click();
    }

    function quickWaterPlant(event, plantId) {
      event.stopPropagation();
      const plant = state.plants.find(p => p.id === plantId);
      if (!plant) return;
      plant.lastWatered = getRelativeDateISO(0);
      saveState();
      renderPlantsGrid();
      showToast(`${plant.commonName} regada.`);
    }

    function quickFertilizePlant(event, plantId) {
      event.stopPropagation();
      const plant = state.plants.find(p => p.id === plantId);
      if (!plant) return;
      const today = getRelativeDateISO(0);
      plant.lastFertilizedDate = today;
      if (!plant.checklist) plant.checklist = { mist: false, fertilize: true, rotate: false };
      plant.checklist.fertilize = true;
      plant.logs = plant.logs || [];
      plant.logs.unshift({
        id: 'l-' + Date.now(),
        date: today,
        type: 'Adubação',
        note: 'Adubação registrada.'
      });
      saveState();
      renderPlantsGrid();
      showToast(`${plant.commonName} adubada.`);
    }

    // =========================================================================
    // FILTROS E BUSCA
    // =========================================================================
    function setQuickStatusFilter(status) {
      state.statusFilter = status;
      updateFilterButtonsUI();
      renderPlantsGrid();
    }

    function resetFilters() {
      state.searchQuery = '';
      state.statusFilter = 'all';
      const desktopSearch = document.getElementById('search-input-desktop');
      const mobileSearch = document.getElementById('search-input-mobile');
      if (desktopSearch) desktopSearch.value = '';
      if (mobileSearch) mobileSearch.value = '';
      updateFilterButtonsUI();
      renderPlantsGrid();
    }

    function updateFilterButtonsUI() {
      document.querySelectorAll('.status-btn').forEach(btn => {
        const active = btn.dataset.status === state.statusFilter;
        btn.className = active
          ? 'status-btn px-3 py-1.5 rounded-[3px] text-xs font-medium transition-colors whitespace-nowrap cursor-pointer bg-moss-900 text-white'
          : 'status-btn px-3 py-1.5 rounded-[3px] text-xs font-medium transition-colors whitespace-nowrap cursor-pointer text-stone-600 hover:bg-cream-100';
      });
    }

    function bindFilterAndSearchEvents() {
      const desktopSearch = document.getElementById('search-input-desktop');
      const mobileSearch = document.getElementById('search-input-mobile');

      const handleSearch = (val) => {
        state.searchQuery = val;
        if (desktopSearch && desktopSearch.value !== val) desktopSearch.value = val;
        if (mobileSearch && mobileSearch.value !== val) mobileSearch.value = val;
        if (state.activeTab === 'pots') renderPotsGrid();
        else renderPlantsGrid();
      };

      if (desktopSearch) desktopSearch.addEventListener('input', (e) => handleSearch(e.target.value));
      if (mobileSearch) mobileSearch.addEventListener('input', (e) => handleSearch(e.target.value));

      document.querySelectorAll('.status-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          state.statusFilter = btn.dataset.status;
          updateFilterButtonsUI();
          renderPlantsGrid();
        });
      });

      const quickInput = document.getElementById('quick-card-photo-input');
      if (quickInput) {
        quickInput.addEventListener('change', async (e) => {
          const file = e.target.files[0];
          const plantId = state.pendingCardPhotoPlantId;
          if (!file || !plantId) return;

          try {
            const base64 = await processImageFile(file);
            const plant = state.plants.find(p => p.id === plantId);
            if (plant) {
              addPhotoToPlantHistory(plant, base64, 'Foto da galeria');
              saveState();
              renderPlantsGrid();
              showToast(`Foto de ${plant.commonName} atualizada.`);
            }
          } catch (err) {
            showToast(err.message || 'Erro ao enviar foto.', 'error');
          } finally {
            state.pendingCardPhotoPlantId = null;
            quickInput.value = '';
          }
        });
      }
    }

    // =========================================================================
    // MODAL DE DETALHES DA PLANTA
    // =========================================================================
    function openPlantDetailModal(plantId) {
      state.selectedPlantId = plantId;
      const plant = state.plants.find(p => p.id === plantId);
      if (!plant) return;

      const fert = getFertilizeStatus(plant);
      const linkedPot = state.pots.find(pot => pot.plantId === plant.id);

      document.getElementById('detail-common-name').textContent = plant.commonName;
      document.getElementById('detail-scientific-name').textContent = plant.scientificName || '';
      document.getElementById('detail-light').textContent = plant.light;
      document.getElementById('detail-water-freq').textContent = `Rega: ${plant.waterFreqDays}d`;
      document.getElementById('detail-fertilize-info').textContent = `Adubo: ${fert.label}`;

      const potBadge = document.getElementById('detail-pot-info');
      if (linkedPot) {
        potBadge.textContent = `${linkedPot.name} (${linkedPot.diameterTop}×${linkedPot.height}cm)`;
        potBadge.classList.remove('hidden');
      } else {
        potBadge.classList.add('hidden');
      }

      const avatarImg = document.getElementById('detail-avatar-img');
      const avatarPlaceholder = document.getElementById('detail-avatar-placeholder');
      if (plant.photo) {
        avatarImg.src = plant.photo;
        avatarImg.classList.remove('hidden');
        avatarPlaceholder.classList.add('hidden');
      } else {
        avatarImg.classList.add('hidden');
        avatarPlaceholder.innerHTML = getDefaultBotanicalPortrait(plant);
        avatarPlaceholder.classList.remove('hidden');
      }

      const propBadge = document.getElementById('detail-prop-badge');
      if (plant.isPropagating) propBadge.classList.remove('hidden');
      else propBadge.classList.add('hidden');

      document.getElementById('log-date').value = getRelativeDateISO(0);

      updateCareChipsUI(plant);
      renderPhotoHistoryGallery(plant);
      renderGeminiRecommendationBox(plant);
      renderTimeline(plant);

      document.getElementById('plant-detail-modal').classList.remove('hidden');
      document.body.style.overflow = 'hidden';
      refreshIcons();

      if (!plant.geminiAdvice) {
        generateGeminiPlantRecommendation(false);
      }
    }

    function closePlantDetailModal() {
      document.getElementById('plant-detail-modal').classList.add('hidden');
      document.body.style.overflow = '';
      state.selectedPlantId = null;
    }

    async function handleDetailProfilePhotoUpload(event) {
      const file = event.target.files[0];
      const plant = state.plants.find(p => p.id === state.selectedPlantId);
      if (!file || !plant) return;

      try {
        const base64 = await processImageFile(file);
        addPhotoToPlantHistory(plant, base64, 'Foto da galeria');
        saveState();
        openPlantDetailModal(plant.id);
        renderPlantsGrid();
        showToast('Foto adicionada.');
      } catch (err) {
        showToast(err.message || 'Erro ao carregar foto.', 'error');
      } finally {
        event.target.value = '';
      }
    }

    function renderPhotoHistoryGallery(plant) {
      const grid = document.getElementById('detail-photo-history-grid');
      const history = Array.isArray(plant.photoHistory) ? plant.photoHistory : [];

      if (history.length === 0) {
        grid.innerHTML = `
          <div class="col-span-full py-5 text-center bg-cream-50 rounded-[3px] border border-dashed border-cream-200 text-xs text-stone-400">
            Nenhuma foto da galeria enviada ainda.
          </div>
        `;
        return;
      }

      grid.innerHTML = history.map((item, idx) => {
        const isCurrentProfile = plant.photo === item.dataUrl;
        return `
          <div class="group relative aspect-square rounded-[3px] overflow-hidden border ${isCurrentProfile ? 'border-moss-900 ring-2 ring-moss-900/15' : 'border-cream-200'} bg-cream-50">
            <img
              src="${item.dataUrl}"
              alt="${item.caption || 'Foto'}"
              onclick="openPhotoLightbox('${item.id}')"
              class="w-full h-full object-cover cursor-pointer"
            />
            <div class="absolute inset-x-0 bottom-0 bg-stone-950/65 px-2 py-1 pointer-events-none">
              <p class="text-[10px] text-white">${formatDateBR(item.date)}</p>
            </div>
            ${isCurrentProfile ? `
              <span class="absolute top-1.5 left-1.5 bg-moss-900 text-white text-[9px] font-semibold px-1.5 py-0.5 rounded-[3px]">
                Perfil
              </span>
            ` : `
              <button
                type="button"
                onclick="setPhotoAsProfile('${item.id}')"
                class="opacity-0 group-hover:opacity-100 transition-opacity absolute top-1.5 left-1.5 bg-white text-moss-900 text-[9px] font-semibold px-1.5 py-0.5 rounded-[3px] cursor-pointer"
              >
                Usar
              </button>
            `}
            ${history.length > 1 || idx > 0 ? `
              <button
                type="button"
                onclick="deleteHistoryPhoto('${item.id}')"
                class="opacity-0 group-hover:opacity-100 transition-opacity absolute top-1.5 right-1.5 w-5 h-5 rounded-[3px] bg-stone-900/75 text-white flex items-center justify-center cursor-pointer"
              >
                <i data-lucide="x" class="w-3 h-3"></i>
              </button>
            ` : ''}
          </div>
        `;
      }).join('');

      refreshIcons();
    }

    function setPhotoAsProfile(photoId) {
      const plant = state.plants.find(p => p.id === state.selectedPlantId);
      if (!plant) return;
      const item = (plant.photoHistory || []).find(ph => ph.id === photoId);
      if (!item) return;
      plant.photo = item.dataUrl;
      saveState();
      openPlantDetailModal(plant.id);
      renderPlantsGrid();
      showToast('Foto de perfil atualizada.');
    }

    function deleteHistoryPhoto(photoId) {
      const plant = state.plants.find(p => p.id === state.selectedPlantId);
      if (!plant) return;
      const idx = (plant.photoHistory || []).findIndex(ph => ph.id === photoId);
      if (idx === -1) return;
      const removed = plant.photoHistory[idx];
      plant.photoHistory.splice(idx, 1);
      if (plant.photo === removed.dataUrl) {
        plant.photo = plant.photoHistory[0] ? plant.photoHistory[0].dataUrl : null;
      }
      saveState();
      openPlantDetailModal(plant.id);
      renderPlantsGrid();
      showToast('Foto removida.');
    }

    function openPhotoLightbox(photoId) {
      const plant = state.plants.find(p => p.id === state.selectedPlantId);
      if (!plant) return;
      const item = (plant.photoHistory || []).find(ph => ph.id === photoId);
      if (!item) return;

      document.getElementById('lightbox-img').src = item.dataUrl;
      document.getElementById('lightbox-date').textContent = formatDateBR(item.date);
      document.getElementById('lightbox-caption').textContent = item.caption || 'Registro visual';
      document.getElementById('lightbox-set-profile-btn').onclick = () => {
        setPhotoAsProfile(photoId);
        closePhotoLightbox();
      };
      document.getElementById('photo-lightbox-modal').classList.remove('hidden');
      refreshIcons();
    }

    function closePhotoLightbox() {
      document.getElementById('photo-lightbox-modal').classList.add('hidden');
    }

    // =========================================================================
    // GEMINI
    // =========================================================================
    function renderGeminiRecommendationBox(plant) {
      const contentEl = document.getElementById('gemini-advice-content');
      const timeEl = document.getElementById('gemini-advice-timestamp');

      if (plant.geminiAdvice && plant.geminiAdvice.text) {
        timeEl.textContent = `Atualizado em ${formatDateBR(plant.geminiAdvice.date)}`;
        contentEl.innerHTML = plant.geminiAdvice.text
          .replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;')
          .replace(/\*\*(.*?)\*\*/g, '<strong class="text-moss-900">$1</strong>')
          .replace(/\n/g, '<br/>');
      } else {
        timeEl.textContent = 'Análise botânica';
        contentEl.innerHTML = `Clique em <strong>Analisar Agora</strong> para avaliar ${plant.commonName}.`;
      }
    }

    function buildLocalFallbackRecommendation(plant) {
      const water = getWaterStatus(plant);
      const fert = getFertilizeStatus(plant);
      const issues = [];

      if (water.needsWater) {
        issues.push(`• **Rega:** Ciclo de ${plant.waterFreqDays} dias vencido (${water.label.toLowerCase()}). Verifique o substrato e regue.`);
      }
      if (fert.needsFertilize) {
        issues.push(`• **Adubação:** ${fert.daysSince === null ? 'Sem registro de adubação.' : `${fert.daysSince} dias desde a última adubação.`} Vale aplicar adubo equilibrado.`);
      }

      if (issues.length === 0) {
        return `✅ **Tudo ótimo com a sua ${plant.commonName}!**\nA rotina de rega e adubação está em dia para **${plant.light}**.`;
      }

      return `🌿 **Diagnóstico (${plant.commonName}):**\n${issues.join('\n')}`;
    }

    async function callGeminiWithRetry(payload, maxRetries = 3) {
      const apiKey = localStorage.getItem(GEMINI_KEY_STORAGE) || "";
      const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;

      for (let attempt = 0; attempt <= maxRetries; attempt++) {
        try {
          const response = await fetch(apiUrl, {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(payload)
          });
          if (!response.ok) throw new Error(`HTTP ${response.status}`);
          const data = await response.json();
          const text = data?.candidates?.[0]?.content?.parts?.[0]?.text;
          if (text) return text.trim();
          throw new Error('Resposta vazia');
        } catch (err) {
          if (attempt === maxRetries) throw err;
          await new Promise(res => setTimeout(res, Math.pow(2, attempt) * 1000));
        }
      }
    }

    async function generateGeminiPlantRecommendation(forceNotify = false) {
      const plant = state.plants.find(p => p.id === state.selectedPlantId);
      if (!plant || state.isGeminiLoading) return;

      state.isGeminiLoading = true;
      const btn = document.getElementById('btn-refresh-gemini');
      const contentEl = document.getElementById('gemini-advice-content');

      if (btn) {
        btn.disabled = true;
        btn.innerHTML = `<i data-lucide="loader-2" class="w-3 h-3 animate-spin"></i><span>Analisando...</span>`;
      }
      contentEl.innerHTML = `<span class="text-stone-400">Analisando ${plant.commonName}...</span>`;
      refreshIcons();

      const water = getWaterStatus(plant);
      const fert = getFertilizeStatus(plant);

      const promptText = [
        `Você é um especialista botânico prático ajudando no app "Meu Jardim".`,
        `Analise esta planta e dê uma recomendação curta em Português (máximo 3 linhas):`,
        `- Nome: ${plant.commonName} (${plant.scientificName || ''})`,
        `- Luz: ${plant.light}`,
        `- Rega: a cada ${plant.waterFreqDays}d (${water.label})`,
        `- Adubação: a cada ${plant.fertilizeIntervalDays || 30}d (última: ${fert.label})`,
        `- Status: ${plant.status || ''}`,
        `Se estiver tudo bem, diga claramente que está tudo ótimo! Use **negrito** apenas nos pontos principais.`
      ].join('\n');

      const parts = [{ text: promptText }];
      if (plant.photo && plant.photo.startsWith('data:image/')) {
        const [meta, base64Data] = plant.photo.split(',');
        const mimeMatch = meta.match(/data:(image\/[a-zA-Z0-9+.-]+);base64/);
        if (base64Data && mimeMatch) {
          parts.push({ inlineData: { mimeType: mimeMatch[1], data: base64Data } });
        }
      }

      try {
        const adviceText = await callGeminiWithRetry({ contents: [{ parts }] });
        plant.geminiAdvice = { date: getRelativeDateISO(0), text: adviceText };
        saveState();
        if (state.selectedPlantId === plant.id) renderGeminiRecommendationBox(plant);
        if (forceNotify) showToast('Parecer atualizado.');
      } catch (err) {
        plant.geminiAdvice = { date: getRelativeDateISO(0), text: buildLocalFallbackRecommendation(plant) };
        saveState();
        if (state.selectedPlantId === plant.id) renderGeminiRecommendationBox(plant);
      } finally {
        state.isGeminiLoading = false;
        if (btn) {
          btn.disabled = false;
          btn.innerHTML = `<i data-lucide="refresh-cw" class="w-3 h-3"></i><span>Analisar Agora</span>`;
          refreshIcons();
        }
      }
    }

    // =========================================================================
    // CHECKLIST, REGA, ADUBAÇÃO & DIÁRIO
    // =========================================================================
    function updateCareChipsUI(plant) {
      const checklist = plant.checklist || { mist: false, fertilize: false, rotate: false };
      document.querySelectorAll('.care-chip').forEach(chip => {
        const key = chip.dataset.care;
        const active = Boolean(checklist[key]);
        chip.className = active
          ? 'care-chip px-2.5 py-1.5 rounded-[3px] text-xs font-medium border border-moss-900 bg-moss-900 text-white transition-colors cursor-pointer'
          : 'care-chip px-2.5 py-1.5 rounded-[3px] text-xs font-medium border border-cream-200 bg-cream-50 text-stone-600 hover:bg-cream-100 transition-colors cursor-pointer';
      });
    }

    function toggleCareChecklist(careKey) {
      const plant = state.plants.find(p => p.id === state.selectedPlantId);
      if (!plant) return;
      if (!plant.checklist) plant.checklist = { mist: false, fertilize: false, rotate: false };
      plant.checklist[careKey] = !plant.checklist[careKey];
      if (careKey === 'fertilize' && plant.checklist.fertilize) {
        plant.lastFertilizedDate = getRelativeDateISO(0);
      }
      saveState();
      updateCareChipsUI(plant);
      renderPlantsGrid();
      showToast('Cuidado atualizado.');
    }

    function waterCurrentPlant() {
      const plant = state.plants.find(p => p.id === state.selectedPlantId);
      if (!plant) return;
      plant.lastWatered = getRelativeDateISO(0);
      saveState();
      openPlantDetailModal(plant.id);
      renderPlantsGrid();
      showToast(`${plant.commonName} regada.`);
    }

    function fertilizeCurrentPlant() {
      const plant = state.plants.find(p => p.id === state.selectedPlantId);
      if (!plant) return;
      const today = getRelativeDateISO(0);
      plant.lastFertilizedDate = today;
      if (!plant.checklist) plant.checklist = { mist: false, fertilize: true, rotate: false };
      plant.checklist.fertilize = true;
      plant.logs = plant.logs || [];
      plant.logs.unshift({
        id: 'l-' + Date.now(),
        date: today,
        type: 'Adubação',
        note: 'Adubação realizada.'
      });
      saveState();
      openPlantDetailModal(plant.id);
      renderPlantsGrid();
      showToast(`${plant.commonName} adubada.`);
    }

    function renderTimeline(plant) {
      const container = document.getElementById('detail-timeline');
      const logs = [...(plant.logs || [])].sort((a, b) => b.date.localeCompare(a.date));

      if (logs.length === 0) {
        container.innerHTML = `<p class="text-xs text-stone-400 py-4 text-center">Sem registros ainda.</p>`;
        return;
      }

      container.innerHTML = logs.map((log, idx) => `
        <div class="relative pl-5 pb-3 ${idx === logs.length - 1 ? '' : 'border-l border-cream-200'} ml-1.5">
          <span class="absolute -left-[5px] top-1.5 w-2.5 h-2.5 rounded-full bg-sage-500"></span>
          <div class="bg-cream-50 rounded-[3px] p-3 border border-cream-200/70 space-y-1">
            <div class="flex items-center justify-between gap-2">
              <span class="text-xs font-semibold text-moss-900">${log.type}</span>
              <span class="text-[11px] text-stone-400">${formatDateBR(log.date)}</span>
            </div>
            ${log.note ? `<p class="text-xs text-stone-600">${log.note}</p>` : ''}
            ${log.photo ? `<img src="${log.photo}" alt="Foto" class="mt-1.5 w-20 h-20 object-cover rounded-[3px] border border-cream-200" />` : ''}
          </div>
        </div>
      `).join('');
    }

    async function handleAddGrowthLog(event) {
      event.preventDefault();
      const plant = state.plants.find(p => p.id === state.selectedPlantId);
      if (!plant) return;

      const type = document.getElementById('log-type').value;
      const date = document.getElementById('log-date').value;
      const note = document.getElementById('log-note').value.trim();
      const photoInput = document.getElementById('log-photo');

      let photoBase64 = null;
      if (photoInput.files && photoInput.files[0]) {
        try {
          photoBase64 = await processImageFile(photoInput.files[0]);
        } catch (err) {
          showToast(err.message, 'error');
          return;
        }
      }

      if (type === 'Adubação') {
        plant.lastFertilizedDate = date;
        if (!plant.checklist) plant.checklist = { mist: false, fertilize: true, rotate: false };
        plant.checklist.fertilize = true;
      }

      plant.logs = plant.logs || [];
      plant.logs.push({
        id: 'l-' + Date.now(),
        date,
        type,
        note: note || type,
        photo: photoBase64
      });

      if (note) plant.status = note;
      if (type === 'Propagação na água') plant.isPropagating = true;
      if (photoBase64) addPhotoToPlantHistory(plant, photoBase64, `${type}${note ? `: ${note}` : ''}`);

      saveState();
      document.getElementById('log-note').value = '';
      photoInput.value = '';
      openPlantDetailModal(plant.id);
      renderPlantsGrid();
      showToast('Registro salvo.');
    }

    // =========================================================================
    // MODAL DE CADASTRO / EDIÇÃO DE PLANTA
    // =========================================================================
    function updateFormPhotoPreviewUI(dataUrl, statusText) {
      const preview = document.getElementById('form-photo-preview');
      const placeholder = document.getElementById('form-photo-placeholder');
      const statusEl = document.getElementById('form-photo-status');
      const removeBtn = document.getElementById('btn-remove-form-photo');

      statusEl.textContent = statusText;
      if (dataUrl) {
        preview.src = dataUrl;
        preview.classList.remove('hidden');
        placeholder.classList.add('hidden');
        removeBtn.classList.remove('hidden');
      } else {
        preview.src = '';
        preview.classList.add('hidden');
        placeholder.classList.remove('hidden');
        removeBtn.classList.add('hidden');
      }
    }

    async function handleFormPhotoSelect(event) {
      const file = event.target.files[0];
      if (!file) return;
      try {
        const base64 = await processImageFile(file);
        state.formTempPhoto = base64;
        updateFormPhotoPreviewUI(base64, file.name);
      } catch (err) {
        showToast(err.message || 'Erro ao carregar foto.', 'error');
      }
    }

    function clearFormPhoto() {
      state.formTempPhoto = '__REMOVE__';
      const input = document.getElementById('new-plant-photo');
      if (input) input.value = '';
      updateFormPhotoPreviewUI(null, 'Foto removida');
    }

    function populatePlantFormPotSelect(selectedPlantId = null) {
      const select = document.getElementById('new-pot-id');
      if (!select) return;
      const currentPot = selectedPlantId ? state.pots.find(p => p.plantId === selectedPlantId) : null;
      select.innerHTML = `<option value="">Sem vaso vinculado</option>` +
        state.pots.map(pot => {
          const occupant = pot.plantId && pot.plantId !== selectedPlantId
            ? state.plants.find(pl => pl.id === pot.plantId)
            : null;
          return `<option value="${pot.id}">${pot.name} (${pot.diameterTop}×${pot.height}cm)${occupant ? ` — ${occupant.commonName}` : ''}</option>`;
        }).join('');
      select.value = currentPot ? currentPot.id : '';
    }

    function openAddPlantModal() {
      const form = document.getElementById('add-plant-form');
      if (form) form.reset();
      document.getElementById('edit-plant-id').value = '';
      document.getElementById('plant-form-modal-title').textContent = 'Nova Planta';
      document.getElementById('plant-form-submit-btn').textContent = 'Salvar Planta';
      document.getElementById('new-water-days').value = 5;
      document.getElementById('new-fertilize-days').value = 30;
      document.getElementById('new-last-fertilized').value = '';
      populatePlantFormPotSelect(null);
      state.formTempPhoto = null;
      updateFormPhotoPreviewUI(null, 'Nenhuma foto selecionada');
      document.getElementById('add-plant-modal').classList.remove('hidden');
      document.body.style.overflow = 'hidden';
    }

    function openEditPlantModal() {
      const plant = state.plants.find(p => p.id === state.selectedPlantId);
      if (!plant) return;
      document.getElementById('edit-plant-id').value = plant.id;
      document.getElementById('plant-form-modal-title').textContent = `Editar ${plant.commonName}`;
      document.getElementById('plant-form-submit-btn').textContent = 'Salvar';
      document.getElementById('new-common-name').value = plant.commonName;
      document.getElementById('new-scientific-name').value = plant.scientificName || '';
      document.getElementById('new-light').value = plant.light;
      document.getElementById('new-water-days').value = plant.waterFreqDays;
      document.getElementById('new-fertilize-days').value = plant.fertilizeIntervalDays || 30;
      document.getElementById('new-last-fertilized').value = plant.lastFertilizedDate || '';
      document.getElementById('new-status').value = plant.status || '';
      document.getElementById('new-propagating').checked = Boolean(plant.isPropagating);
      populatePlantFormPotSelect(plant.id);
      state.formTempPhoto = null;
      updateFormPhotoPreviewUI(plant.photo, plant.photo ? 'Foto atual salva' : 'Nenhuma foto selecionada');
      document.getElementById('add-plant-modal').classList.remove('hidden');
      document.body.style.overflow = 'hidden';
    }

    function closeAddPlantModal() {
      document.getElementById('add-plant-modal').classList.add('hidden');
      state.formTempPhoto = null;
      if (document.getElementById('plant-detail-modal').classList.contains('hidden')) {
        document.body.style.overflow = '';
      }
    }

    function handleSavePlantForm(event) {
      event.preventDefault();
      const editId = document.getElementById('edit-plant-id').value;
      const commonName = document.getElementById('new-common-name').value.trim();
      const scientificName = document.getElementById('new-scientific-name').value.trim();
      const light = document.getElementById('new-light').value;
      const waterFreqDays = parseInt(document.getElementById('new-water-days').value, 10) || 5;
      const fertilizeIntervalDays = parseInt(document.getElementById('new-fertilize-days').value, 10) || 30;
      const lastFertilizedDate = document.getElementById('new-last-fertilized').value || null;
      const selectedPotId = document.getElementById('new-pot-id').value || '';
      const status = document.getElementById('new-status').value.trim() || 'Em cultivo';
      const isPropagating = document.getElementById('new-propagating').checked;

      const syncPotAssignment = (targetPlantId) => {
        state.pots.forEach(p => {
          if (p.plantId === targetPlantId && p.id !== selectedPotId) p.plantId = '';
          if (p.id === selectedPotId) p.plantId = targetPlantId;
        });
      };

      if (editId) {
        const plant = state.plants.find(p => p.id === editId);
        if (!plant) return;
        Object.assign(plant, { commonName, scientificName, light, waterFreqDays, fertilizeIntervalDays, lastFertilizedDate, status, isPropagating });
        syncPotAssignment(plant.id);
        if (state.formTempPhoto === '__REMOVE__') plant.photo = null;
        else if (state.formTempPhoto) addPhotoToPlantHistory(plant, state.formTempPhoto, 'Foto atualizada');
        saveState();
        closeAddPlantModal();
        renderPlantsGrid();
        if (state.selectedPlantId === plant.id) openPlantDetailModal(plant.id);
        showToast('Planta atualizada.');
        return;
      }

      const today = getRelativeDateISO(0);
      const initialPhoto = state.formTempPhoto && state.formTempPhoto !== '__REMOVE__' ? state.formTempPhoto : null;
      const newPlant = {
        id: 'plant-' + Date.now(),
        commonName, scientificName, light, waterFreqDays,
        lastWatered: today,
        fertilizeIntervalDays, lastFertilizedDate, status, isPropagating,
        photo: initialPhoto,
        photoHistory: initialPhoto ? [{ id: 'ph-' + Date.now(), date: today, caption: 'Foto inicial', dataUrl: initialPhoto }] : [],
        geminiAdvice: null,
        checklist: { mist: false, fertilize: Boolean(lastFertilizedDate), rotate: false },
        logs: [{ id: 'l-' + Date.now(), date: today, type: 'Observação', note: status }]
      };

      state.plants.unshift(newPlant);
      syncPotAssignment(newPlant.id);
      saveState();
      closeAddPlantModal();
      renderPlantsGrid();
      showToast(`${commonName} adicionada.`);
    }

    // =========================================================================
    // EXCLUSÃO, CONFIRMAÇÃO E BACKUP
    // =========================================================================
    let confirmCallback = null;

    function openConfirmModal(title, message, onConfirm) {
      document.getElementById('confirm-title').textContent = title;
      document.getElementById('confirm-message').textContent = message;
      confirmCallback = onConfirm;
      document.getElementById('confirm-modal').classList.remove('hidden');
    }

    function closeConfirmModal() {
      document.getElementById('confirm-modal').classList.add('hidden');
      confirmCallback = null;
    }

    document.getElementById('confirm-yes-btn').addEventListener('click', () => {
      if (typeof confirmCallback === 'function') confirmCallback();
      closeConfirmModal();
    });

    function confirmDeleteCurrentPlant() {
      const plant = state.plants.find(p => p.id === state.selectedPlantId);
      if (!plant) return;
      openConfirmModal(`Remover ${plant.commonName}?`, 'O histórico desta planta será excluído.', () => {
        state.plants = state.plants.filter(p => p.id !== plant.id);
        state.pots.forEach(pot => { if (pot.plantId === plant.id) pot.plantId = ''; });
        saveState();
        closePlantDetailModal();
        renderPlantsGrid();
        showToast('Planta removida.');
      });
    }

    function openResetConfirmModal() {
      openConfirmModal('Restaurar coleção original?', 'As alterações atuais serão substituídas.', () => {
        state.plants = getInitialSeedPlants();
        state.pots = getInitialSeedPots();
        saveState();
        resetFilters();
        renderPotsGrid();
        showToast('Coleção restaurada.');
      });
    }

    function exportBackupJSON() {
      const blob = new Blob([JSON.stringify({ version: 6, plants: state.plants, pots: state.pots }, null, 2)], { type: 'application/json' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `meu-jardim-${getRelativeDateISO(0)}.json`;
      document.body.appendChild(a);
      a.click();
      a.remove();
      URL.revokeObjectURL(url);
      showToast('Backup exportado.');
    }

    function importBackupJSON(event) {
      const file = event.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = (e) => {
        try {
          const imported = JSON.parse(e.target.result);
          if (Array.isArray(imported)) state.plants = imported;
          else if (imported && Array.isArray(imported.plants)) {
            state.plants = imported.plants;
            if (Array.isArray(imported.pots)) state.pots = imported.pots;
          }
          saveState();
          renderPlantsGrid();
          renderPotsGrid();
          showToast('Backup importado.');
        } catch (err) {
          showToast('Arquivo inválido.', 'error');
        }
      };
      reader.readAsText(file);
      event.target.value = '';
    }

    document.addEventListener('keydown', (e) => {
      if (e.key === 'Escape') {
        const lightbox = document.getElementById('photo-lightbox-modal');
        if (lightbox && !lightbox.classList.contains('hidden')) { closePhotoLightbox(); return; }
        closePlantDetailModal();
        closeAddPlantModal();
        closePotModal();
        closeApiSettingsModal();
        closeBatchMatchModal();
        closeConfirmModal();
      }
    });

    window.addEventListener('DOMContentLoaded', async () => {
      await loadState();
      bindFilterAndSearchEvents();
      renderPlantsGrid();
      renderPotsGrid();
      refreshIcons();
    });
  </script>
</body>
</html>
