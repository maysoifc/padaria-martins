
<script setup>
import { ref, computed, onMounted } from "vue";
import { useRouter } from "vue-router";
import "@/assets/css/carteira.css";

const router = useRouter();

const API_URL = (
  import.meta.env.VITE_API_BASE_URL || "http://127.0.0.1:8000/api"
).replace(/\/+$/, "");

const cartoes = ref([]);
const cartaoAtual = ref(0);

const mostrarFormulario = ref(false);
const carregando = ref(true);
const salvando = ref(false);
const erro = ref("");

const formularioInicial = () => ({
  titular: "",
  validade: "",
  bandeira: "Visa",
});

const novoCartao = ref(formularioInicial());

const titularPreview = computed(() =>
  novoCartao.value.titular.trim().toUpperCase() || "NOME DO TITULAR"
);

const validadePreview = computed(() =>
  novoCartao.value.validade || "00/00"
);

const cartaoSelecionado = computed(
  () => cartoes.value[cartaoAtual.value] || null
);

// =========================================================
// AUTENTICAÇÃO
// =========================================================

const obterToken = () => localStorage.getItem("token");

const obterHeaders = (json = false) => {
  const token = obterToken();

  return {
    ...(json ? { "Content-Type": "application/json" } : {}),
    ...(token ? { Authorization: `Bearer ${token}` } : {}),
  };
};

// =========================================================
// RESPOSTAS DA API
// =========================================================

const lerResposta = async (response) => {
  const texto = await response.text();

  let dados = {};

  if (texto) {
    try {
      dados = JSON.parse(texto);
    } catch {
      dados = { detail: texto };
    }
  }

  if (!response.ok) {
    throw new Error(
      dados.detail ||
      dados.erro ||
      dados.message ||
      "Não foi possível concluir a operação."
    );
  }

  return dados;
};

const extrairLista = (dados) => {
  if (Array.isArray(dados)) return dados;
  if (Array.isArray(dados?.results)) return dados.results;
  if (Array.isArray(dados?.cartoes)) return dados.cartoes;
  if (Array.isArray(dados?.data)) return dados.data;

  return [];
};

// =========================================================
// NORMALIZAÇÃO
// =========================================================

const normalizarCartao = (cartao) => ({
  id: cartao.id ?? cartao.pk,
  bandeira: cartao.bandeira || "Cartão",
  final: cartao.final || "0000",
  titular: cartao.titular || "TITULAR",
  validade: cartao.validade || "--/--",
  principal: Boolean(cartao.principal),
});

// =========================================================
// CARREGAR CARTÕES DA CONTA
// =========================================================

const carregarCartoes = async () => {
  carregando.value = true;
  erro.value = "";

  try {
    if (!obterToken()) {
      cartoes.value = [];
      erro.value = "Entre na sua conta para acessar sua carteira.";
      return;
    }

    const response = await fetch(`${API_URL}/cartoes/`, {
      method: "GET",
      headers: obterHeaders(),
    });

    const dados = await lerResposta(response);

    cartoes.value = extrairLista(dados).map(normalizarCartao);

    const principal = cartoes.value.findIndex(
      (cartao) => cartao.principal
    );

    cartaoAtual.value = principal >= 0 ? principal : 0;
  } catch (error) {
    console.error("Erro ao carregar cartões:", error);
    cartoes.value = [];
    erro.value = error.message || "Não foi possível carregar os cartões.";
  } finally {
    carregando.value = false;
  }
};

// =========================================================
// FORMATAÇÃO DA VALIDADE
// =========================================================

const formatarValidade = () => {
  const numeros = novoCartao.value.validade
    .replace(/\D/g, "")
    .slice(0, 4);

  novoCartao.value.validade =
    numeros.length > 2
      ? `${numeros.slice(0, 2)}/${numeros.slice(2)}`
      : numeros;
};

// =========================================================
// VALIDAÇÃO
// =========================================================

const validarFormulario = () => {
  const titular = novoCartao.value.titular.trim();
  const validade = novoCartao.value.validade;

  if (!titular) {
    erro.value = "Digite o nome do titular.";
    return false;
  }

  if (!/^[a-zA-ZÀ-ÿ\s]+$/.test(titular)) {
    erro.value = "Digite um nome válido.";
    return false;
  }

  if (!/^\d{2}\/\d{2}$/.test(validade)) {
    erro.value = "Digite a validade no formato MM/AA.";
    return false;
  }

  const [mes, ano] = validade.split("/").map(Number);

  if (mes < 1 || mes > 12) {
    erro.value = "Digite um mês válido.";
    return false;
  }

  const anoAtual = new Date().getFullYear() % 100;
  const mesAtual = new Date().getMonth() + 1;

  if (
    ano < anoAtual ||
    (ano === anoAtual && mes < mesAtual)
  ) {
    erro.value = "A validade informada já passou.";
    return false;
  }

  return true;
};

// =========================================================
// ADICIONAR CARTÃO SIMULADO
// =========================================================

const gerarTokenSimulado = () => {
  const identificador =
    typeof crypto !== "undefined" && crypto.randomUUID
      ? crypto.randomUUID()
      : `${Date.now()}-${Math.random().toString(36).slice(2)}`;

  return `SIMULACAO-${identificador}`;
};

const adicionarCartao = async () => {
  erro.value = "";

  if (salvando.value) return;

  if (!obterToken()) {
    erro.value = "Entre na sua conta para cadastrar um cartão.";
    return;
  }

  if (!validarFormulario()) return;

  salvando.value = true;

  try {
    const corpo = {
      token: gerarTokenSimulado(),
      bandeira: novoCartao.value.bandeira,
      final: "0000",
      titular: novoCartao.value.titular.trim().toUpperCase(),
      validade: novoCartao.value.validade,
      principal: cartoes.value.length === 0,
    };

    const response = await fetch(`${API_URL}/cartoes/`, {
      method: "POST",
      headers: obterHeaders(true),
      body: JSON.stringify(corpo),
    });

    const dados = await lerResposta(response);

    const cartaoSalvo = normalizarCartao(dados);

    await carregarCartoes();

    if (cartaoSalvo.id) {
      const indice = cartoes.value.findIndex(
        (cartao) => String(cartao.id) === String(cartaoSalvo.id)
      );

      if (indice >= 0) cartaoAtual.value = indice;
    }

    fecharFormulario();

    window.alert("Cartão de simulação cadastrado com sucesso!");
  } catch (error) {
    console.error("Erro ao cadastrar cartão:", error);

    erro.value =
      error.message || "Não foi possível cadastrar o cartão.";
  } finally {
    salvando.value = false;
  }
};

// =========================================================
// REMOVER CARTÃO
// =========================================================

const removerCartao = async (id) => {
  if (!id) return;

  const confirmar = window.confirm(
    "Deseja realmente remover este cartão da sua carteira?"
  );

  if (!confirmar) return;

  try {
    const response = await fetch(`${API_URL}/cartoes/${id}/`, {
      method: "DELETE",
      headers: obterHeaders(),
    });

    await lerResposta(response);

    await carregarCartoes();

    window.alert("Cartão removido com sucesso!");
  } catch (error) {
    console.error("Erro ao remover cartão:", error);

    window.alert(
      error.message || "Não foi possível remover o cartão."
    );
  }
};

// =========================================================
// DEFINIR CARTÃO PRINCIPAL
// =========================================================

const definirPrincipal = async (cartao) => {
  if (!cartao?.id || cartao.principal) return;

  try {
    const response = await fetch(
      `${API_URL}/cartoes/${cartao.id}/`,
      {
        method: "PATCH",
        headers: obterHeaders(true),
        body: JSON.stringify({ principal: true }),
      }
    );

    await lerResposta(response);

    await carregarCartoes();
  } catch (error) {
    console.error("Erro ao definir cartão principal:", error);

    window.alert(
      error.message ||
      "Não foi possível definir o cartão principal."
    );
  }
};

// =========================================================
// CARROSSEL
// =========================================================

const proximoCartao = () => {
  if (!cartoes.value.length) return;

  cartaoAtual.value =
    (cartaoAtual.value + 1) % cartoes.value.length;
};

const cartaoAnterior = () => {
  if (!cartoes.value.length) return;

  cartaoAtual.value =
    (cartaoAtual.value - 1 + cartoes.value.length) %
    cartoes.value.length;
};

// =========================================================
// FORMULÁRIO
// =========================================================

const fecharFormulario = () => {
  mostrarFormulario.value = false;
  erro.value = "";
  novoCartao.value = formularioInicial();
};

const abrirFormulario = () => {
  erro.value = "";
  mostrarFormulario.value = true;
};

// =========================================================
// NAVEGAÇÃO
// =========================================================

const voltar = () => router.back();

onMounted(carregarCartoes);
</script>

<template>
  <div class="carteira-page">
    <header class="page-header">
      <button
        class="back-button"
        aria-label="Voltar"
        @click="voltar"
      >
        <i class="fa-solid fa-arrow-left"></i>
      </button>

      <div>
        <span class="eyebrow">CARTEIRA</span>
        <h1>Meus cartões</h1>
        <p>Gerencie seus cartões de pagamento</p>
      </div>
    </header>

    <main class="carteira-container">

      <section class="wallet-intro">
        <div class="wallet-icon">
          <i class="fa-solid fa-credit-card"></i>
        </div>

        <div>
          <strong>Cartões de pagamento</strong>
          <p>Consulte os cartões simulados cadastrados na sua conta.</p>
        </div>
      </section>

      <!-- CARREGAMENTO -->
      <section v-if="carregando" class="empty-state">
        <div class="empty-icon">
          <i class="fa-solid fa-spinner fa-spin"></i>
        </div>

        <h2>Carregando carteira...</h2>
        <p>Estamos buscando seus cartões.</p>
      </section>

      <template v-else>

        <!-- CARROSSEL -->
        <section v-if="cartoes.length" class="cartoes-carousel">

          <button
            v-if="cartoes.length > 1"
            class="carousel-arrow left"
            aria-label="Cartão anterior"
            @click="cartaoAnterior"
          >
            <i class="fa-solid fa-chevron-left"></i>
          </button>

          <div class="carousel-window">
            <div
              class="carousel-track"
              :style="{
                transform: `translateX(-${cartaoAtual * 100}%)`
              }"
            >
              <article
                v-for="cartao in cartoes"
                :key="cartao.id"
                class="cartao-slide"
              >
                <div class="cartao-wrapper">

                  <div class="cartao">
                    <div class="cartao-top">
                      <span class="cartao-bandeira">
                        {{ cartao.bandeira }}
                      </span>

                      <div class="card-actions">
                        <span
                          v-if="cartao.principal"
                          class="principal-badge"
                        >
                          <i class="fa-solid fa-star"></i>
                          Principal
                        </span>

                        <button
                          class="remove-button"
                          aria-label="Remover cartão"
                          @click.stop="removerCartao(cartao.id)"
                        >
                          <i class="fa-solid fa-xmark"></i>
                        </button>
                      </div>
                    </div>

                    <div class="cartao-chip">
                      <span></span>
                      <span></span>
                      <span></span>
                    </div>

                    <div class="cartao-numero">
                      •••• •••• •••• {{ cartao.final }}
                    </div>

                    <div class="cartao-bottom">
                      <div>
                        <span>TITULAR</span>
                        <strong>{{ cartao.titular }}</strong>
                      </div>

                      <div>
                        <span>VALIDADE</span>
                        <strong>{{ cartao.validade }}</strong>
                      </div>
                    </div>
                  </div>

                  <button
                    class="principal-button"
                    :class="{ active: cartao.principal }"
                    :disabled="cartao.principal"
                    @click="definirPrincipal(cartao)"
                  >
                    <i
                      :class="
                        cartao.principal
                          ? 'fa-solid fa-star'
                          : 'fa-regular fa-star'
                      "
                    ></i>

                    {{
                      cartao.principal
                        ? "Cartão principal"
                        : "Usar como principal"
                    }}
                  </button>

                </div>
              </article>
            </div>
          </div>

          <button
            v-if="cartoes.length > 1"
            class="carousel-arrow right"
            aria-label="Próximo cartão"
            @click="proximoCartao"
          >
            <i class="fa-solid fa-chevron-right"></i>
          </button>

          <div
            v-if="cartoes.length > 1"
            class="carousel-dots"
          >
            <button
              v-for="(cartao, index) in cartoes"
              :key="cartao.id"
              class="carousel-dot"
              :class="{ active: cartaoAtual === index }"
              :aria-label="`Ir para o cartão ${index + 1}`"
              @click="cartaoAtual = index"
            ></button>
          </div>

          <div
            v-if="cartoes.length > 1"
            class="carousel-counter"
          >
            {{ cartaoAtual + 1 }} de {{ cartoes.length }}
          </div>
        </section>

        <!-- CARTEIRA VAZIA -->
        <section v-else class="empty-state">
          <div class="empty-icon">
            <i class="fa-regular fa-credit-card"></i>
          </div>

          <h2>Nenhum cartão cadastrado</h2>

          <p>
            Adicione um cartão fictício para testar a carteira
            da aplicação.
          </p>
        </section>

      </template>

      <!-- ERRO -->
      <p v-if="erro && !mostrarFormulario" class="error-message">
        <span>!</span>
        {{ erro }}
      </p>

      <!-- ADICIONAR -->
      <button
        v-if="!mostrarFormulario"
        class="add-card-button"
        @click="abrirFormulario"
      >
        <span>+</span>
        Adicionar cartão
      </button>

      <!-- FORMULÁRIO -->
      <section v-if="mostrarFormulario" class="form-card">

        <div class="form-header">
          <div>
            <span class="section-label">NOVO CARTÃO</span>
            <h2>Adicionar cartão</h2>
          </div>

          <button
            class="close-button"
            aria-label="Fechar formulário"
            @click="fecharFormulario"
          >
            <i class="fa-solid fa-xmark"></i>
          </button>
        </div>

        <!-- PRÉVIA -->
        <div class="card-preview">
          <div class="preview-top">
            <span>{{ novoCartao.bandeira }}</span>
            <span>SIMULAÇÃO</span>
          </div>

          <div class="preview-chip"></div>

          <strong>•••• •••• •••• 0000</strong>

          <div class="preview-bottom">
            <div>
              <small>TITULAR</small>
              <span>{{ titularPreview }}</span>
            </div>

            <div>
              <small>VALIDADE</small>
              <span>{{ validadePreview }}</span>
            </div>
          </div>
        </div>

        <!-- AVISO -->
        <div class="simulation-note">
          <i class="fa-solid fa-flask"></i>

          <div>
            <strong>Cartão fictício</strong>

            <p>
              Este cadastro é somente para simulação.
              Nenhum número real de cartão ou CVV é solicitado.
            </p>
          </div>
        </div>

        <p v-if="erro" class="error-message">
          <span>!</span>
          {{ erro }}
        </p>

        <!-- CAMPOS -->
        <div class="form-grid">

          <div class="field full">
            <label for="titular">Nome do titular</label>

            <input
              id="titular"
              v-model="novoCartao.titular"
              type="text"
              maxlength="50"
              placeholder="Ex.: Maria da Silva"
              autocomplete="off"
            />
          </div>

          <div class="field">
            <label for="validade">Validade fictícia</label>

            <input
              id="validade"
              v-model="novoCartao.validade"
              type="text"
              inputmode="numeric"
              maxlength="5"
              placeholder="12/30"
              @input="formatarValidade"
            />
          </div>

          <div class="field">
            <label for="bandeira">Bandeira</label>

            <select
              id="bandeira"
              v-model="novoCartao.bandeira"
            >
              <option>Visa</option>
              <option>Mastercard</option>
              <option>Elo</option>
              <option>Hipercard</option>
            </select>
          </div>

        </div>

        <!-- SEGURANÇA -->
        <div class="security-note">
          <span>
            <i class="fa-solid fa-shield-halved"></i>
          </span>

          <p>
            O sistema armazena apenas os dados de identificação
            da simulação. Não são armazenados números completos
            de cartões ou códigos de segurança.
          </p>
        </div>

        <!-- AÇÕES -->
        <div class="form-actions">
          <button
            class="cancel-button"
            :disabled="salvando"
            @click="fecharFormulario"
          >
            Cancelar
          </button>

          <button
            class="save-button"
            :disabled="salvando"
            @click="adicionarCartao"
          >
            <i
              v-if="salvando"
              class="fa-solid fa-spinner fa-spin"
            ></i>

            <template v-else>
              <i class="fa-solid fa-check"></i>
              Salvar cartão
            </template>
          </button>
        </div>

      </section>

      <!-- SEGURANÇA -->
      <div class="security-card">
        <div class="security-icon">
          <i class="fa-solid fa-lock"></i>
        </div>

        <div>
          <strong>Ambiente de simulação</strong>

          <p>
            Nenhuma cobrança real é realizada. Os cartões servem
            apenas para testar a carteira e o checkout.
          </p>
        </div>
      </div>

    </main>
  </div>
</template>
