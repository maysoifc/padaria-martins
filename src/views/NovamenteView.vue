
<script setup>
import { computed, onMounted, ref } from "vue";
import { useRouter } from "vue-router";
import ComprarNovamente from "@/components/ComprarNovamente.vue";

const router = useRouter();

const pedidos = ref([]);
const carregando = ref(true);
const erro = ref("");
const tentativasImagem = ref({});

const API_BASE = (
  import.meta.env.VITE_API_BASE_URL ||
  "http://127.0.0.1:8000/api"
).replace(/\/+$/, "");

const API_ORIGIN = API_BASE.replace(/\/api\/?$/, "");

const imagensLocais = import.meta.glob("../assets/img/*", {
  eager: true,
  query: "?url",
  import: "default",
});

// ======================================================
// IMAGENS
// ======================================================

const normalizarUrl = (imagem) => {
  if (!imagem) return null;

  let valor = imagem;

  if (typeof valor === "object" && valor !== null) {
    valor =
      valor.secure_url ||
      valor.url ||
      valor.imagem ||
      valor.foto ||
      valor.image ||
      valor.path ||
      "";
  }

  if (typeof valor !== "string") return null;

  valor = valor.trim();

  if (!valor || valor === "null" || valor === "undefined") {
    return null;
  }

  const nomeArquivo = valor.split("/").pop()?.split("?")[0];

  const caminhoLocal = Object.keys(imagensLocais).find(
    (arquivo) =>
      arquivo.split("/").pop()?.toLowerCase() ===
      nomeArquivo?.toLowerCase()
  );

  if (caminhoLocal) {
    return imagensLocais[caminhoLocal];
  }

  if (valor.startsWith("//")) {
    return `https:${valor}`;
  }

  if (/^https?:\/\//i.test(valor)) {
    try {
      const url = new URL(valor);

      if (
        url.hostname === "localhost" ||
        url.hostname === "127.0.0.1"
      ) {
        return `${API_ORIGIN}${url.pathname}${url.search}${url.hash}`;
      }

      return valor;
    } catch {
      return null;
    }
  }

  if (valor.startsWith("/")) {
    return `${API_ORIGIN}${valor}`;
  }

  return `${API_ORIGIN}/${valor.replace(/^\/+/, "")}`;
};

const obterFontesImagem = (produto) => {
  if (!produto) return [];

  const campos = [
    produto.imagem_url,
    produto.foto_url,
    produto.image_url,
    produto.url_imagem,
    produto.imagem,
    produto.foto,
    produto.image,
    produto.foto_produto,
    produto.url,
    produto.secure_url,
  ];

  const urls = campos
    .map(normalizarUrl)
    .filter(Boolean);

  return [...new Set(urls)];
};

// ======================================================
// NORMALIZAÇÃO DA RESPOSTA DA API
// ======================================================

const extrairLista = (dados) => {
  if (Array.isArray(dados)) return dados;

  if (Array.isArray(dados?.results)) {
    return dados.results;
  }

  if (Array.isArray(dados?.compras)) {
    return dados.compras;
  }

  if (Array.isArray(dados?.pedidos)) {
    return dados.pedidos;
  }

  return [];
};

const obterItensPedido = (pedido) => {
  const possibilidades = [
    pedido?.itens,
    pedido?.items,
    pedido?.itens_compra,
    pedido?.itensCompra,
    pedido?.produtos,
  ];

  return possibilidades.find(Array.isArray) || [];
};

const normalizarItem = (item) => {
  if (!item || typeof item !== "object") return null;

  const produtoRelacionado =
    item.produto_dados ||
    item.produto_info ||
    item.produtoDados ||
    (typeof item.produto === "object" ? item.produto : null);

  const produto = produtoRelacionado || item;

  const idProduto =
    produto.idProduto ??
    produto.id_produto ??
    produto.id ??
    item.produto_id ??
    item.idProduto ??
    (typeof item.produto === "number" || typeof item.produto === "string"
      ? item.produto
      : null);

  const nome =
    produto.nome ||
    produto.nome_produto ||
    item.nome_produto ||
    item.nome ||
    "Produto";

  const preco =
    produto.preco ??
    produto.preco_atual ??
    item.preco_unitario ??
    item.precoUnitario ??
    item.preco ??
    item.valor_unitario ??
    0;

  const produtoNormalizado = {
    ...item,
    ...produto,
    idProduto,
    nome,
    preco,
  };

  produtoNormalizado.fontesImagem =
    obterFontesImagem(produtoNormalizado);

  return produtoNormalizado;
};

// ======================================================
// CARREGAR COMPRAS DO BANCO DE DADOS
// ======================================================

const carregarPedidos = async () => {
  carregando.value = true;
  erro.value = "";
  pedidos.value = [];

  try {
    const token = localStorage.getItem("token");

    if (!token) {
      throw new Error(
        "Você precisa entrar na sua conta para visualizar suas compras."
      );
    }

    const resposta = await fetch(`${API_BASE}/compras/`, {
      method: "GET",
      headers: {
        Authorization: `Bearer ${token}`,
        Accept: "application/json",
      },
    });

    if (resposta.status === 401 || resposta.status === 403) {
      throw new Error(
        "Sua sessão expirou. Entre novamente na sua conta."
      );
    }

    if (!resposta.ok) {
      throw new Error(
        `Não foi possível carregar suas compras. Erro ${resposta.status}.`
      );
    }

    const dados = await resposta.json();
    const compras = extrairLista(dados);

    pedidos.value = compras.filter((pedido) => {
      const status = String(pedido.status || "")
        .trim()
        .toLowerCase();

      return (
        status !== "cancelado" &&
        status !== "cancelada" &&
        status !== "cancelled" &&
        pedido.cancelado !== true
      );
    });
  } catch (error) {
    console.error("Erro ao carregar compras:", error);
    erro.value =
      error.message || "Ocorreu um erro ao carregar suas compras.";
  } finally {
    carregando.value = false;
  }
};

// ======================================================
// PRODUTOS ÚNICOS
// ======================================================

const produtosUnicos = computed(() => {
  const mapa = new Map();

  for (const pedido of pedidos.value) {
    const itens = obterItensPedido(pedido);

    for (const item of itens) {
      const produto = normalizarItem(item);

      if (!produto || produto.idProduto == null) continue;

      const chave = String(produto.idProduto);

      // Evita repetir produtos comprados em pedidos diferentes.
      if (!mapa.has(chave)) {
        mapa.set(chave, produto);
      }
    }
  }

  return [...mapa.values()];
});

// ======================================================
// CONTROLE DAS IMAGENS
// ======================================================

const obterImagemAtual = (produto) => {
  const chave = String(produto.idProduto);

  const indice = tentativasImagem.value[chave] || 0;

  return produto.fontesImagem?.[indice] || null;
};

const esconderImagem = (produto) => {
  const chave = String(produto.idProduto);

  const indiceAtual = tentativasImagem.value[chave] || 0;

  tentativasImagem.value = {
    ...tentativasImagem.value,
    [chave]: indiceAtual + 1,
  };
};

// ======================================================
// FORMATAÇÃO
// ======================================================

const formatarPreco = (valor) => {
  const numero = Number(valor);

  return (Number.isFinite(numero) ? numero : 0).toLocaleString(
    "pt-BR",
    {
      minimumFractionDigits: 2,
      maximumFractionDigits: 2,
    }
  );
};

// ======================================================
// NAVEGAÇÃO
// ======================================================

const voltar = () => {
  if (window.history.state?.back) {
    router.back();
  } else {
    router.push("/perfil");
  }
};

const irParaMenu = () => {
  router.push("/menu");
};

onMounted(carregarPedidos);
</script>

<template>
  <div class="novamente-view">
    <header class="novamente-header">
      <button
        type="button"
        class="botao-voltar"
        aria-label="Voltar"
        @click="voltar"
      >
        <i class="fa-solid fa-arrow-left"></i>
      </button>

      <div class="header-titulo">
        <span>Seus favoritos de sempre</span>
        <h1>Comprar novamente</h1>
      </div>
    </header>

    <main class="novamente-conteudo">
      <section class="introducao">
        <div class="introducao-icone">
          <i class="fa-solid fa-rotate"></i>
        </div>

        <div>
          <h2>Seus pedidos de sempre</h2>
          <p>
            Encontre aqui produtos que você já comprou
            e peça novamente com facilidade.
          </p>
        </div>
      </section>

      <div
        v-if="carregando"
        class="estado-carregando"
        role="status"
      >
        <i class="fa-solid fa-spinner fa-spin"></i>
        <span>Carregando seus produtos...</span>
      </div>

      <section
        v-else-if="erro"
        class="estado-vazio"
        role="alert"
      >
        <div class="vazio-icone">
          <i class="fa-solid fa-circle-exclamation"></i>
        </div>

        <h2>Não foi possível carregar suas compras</h2>

        <p>{{ erro }}</p>

        <button
          type="button"
          class="botao-menu"
          @click="carregarPedidos"
        >
          <i class="fa-solid fa-rotate"></i>
          Tentar novamente
        </button>
      </section>

      <section
        v-else-if="produtosUnicos.length"
        class="produtos-lista"
        aria-label="Produtos comprados anteriormente"
      >
        <article
          v-for="produto in produtosUnicos"
          :key="produto.idProduto"
          class="produto-card"
        >
          <div
            class="produto-imagem"
            :class="{ 'sem-imagem': !obterImagemAtual(produto) }"
          >
            <img
              v-if="obterImagemAtual(produto)"
              :src="obterImagemAtual(produto)"
              :alt="produto.nome || 'Produto da Padaria Martins'"
              loading="lazy"
              @error="esconderImagem(produto)"
            />

            <div v-else class="imagem-padrao">
              <div class="imagem-padrao-detalhe">
                <i class="fa-solid fa-wheat-awn"></i>
              </div>

              <i class="fa-solid fa-bread-slice"></i>

              <span>PADARIA</span>
              <small>MARTINS</small>
            </div>
          </div>

          <div class="produto-info">
            <h3>{{ produto.nome || "Produto" }}</h3>

            <span class="produto-preco">
              R$ {{ formatarPreco(produto.preco) }}
            </span>

            <ComprarNovamente :produto="produto" />
          </div>
        </article>
      </section>

      <section v-else class="estado-vazio">
        <div class="vazio-icone">
          <i class="fa-solid fa-bag-shopping"></i>
        </div>

        <h2>Nenhuma compra ainda</h2>

        <p>
          Quando você fizer uma compra, os produtos aparecerão
          aqui para comprar novamente.
        </p>

        <button
          type="button"
          class="botao-menu"
          @click="irParaMenu"
        >
          <i class="fa-solid fa-utensils"></i>
          Ver cardápio
        </button>
      </section>
    </main>
  </div>
</template>

<style scoped src="@/assets/css/comprarNovamenteView.css"></style>

<style scoped>
.produto-imagem {
  overflow: hidden;
  position: relative;
  background: #f5eadb;
}

.produto-imagem img {
  width: 100%;
  height: 100%;
  display: block;
  object-fit: cover;
  object-position: center;
}

.produto-imagem.sem-imagem {
  background: #f5eadb;
}

.imagem-padrao {
  width: 100%;
  height: 100%;
  min-height: 110px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  position: relative;
  overflow: hidden;
  background: linear-gradient(145deg, #f7eee2, #e8d3b5);
  color: #5e3023;
}

.imagem-padrao > i {
  font-size: 35px;
  color: #8c5b32;
  margin-bottom: 7px;
}

.imagem-padrao span {
  font-size: 9px;
  font-weight: 800;
  letter-spacing: 2px;
}

.imagem-padrao small {
  font-size: 8px;
  font-weight: 600;
  letter-spacing: 2px;
  color: #a47b49;
}

.imagem-padrao-detalhe {
  position: absolute;
  top: -9px;
  right: -5px;
  font-size: 38px;
  color: #b89764;
  opacity: 0.3;
  transform: rotate(25deg);
}
</style>
