
<script setup>
import { computed, ref, watch } from "vue";
import { useRouter } from "vue-router";
import "@/assets/css/comprarNovamente.css";

const props = defineProps({
  produto: {
    type: Object,
    required: true,
  },
});

const router = useRouter();

const carregando = ref(false);
const erroImagem = ref(false);

const API_URL = (
  import.meta.env.VITE_API_BASE_URL ||
  "http://127.0.0.1:8000/api"
).replace(/\/+$/, "");

const API_ORIGIN = API_URL.replace(/\/api\/?$/, "");

const imagensLocais = import.meta.glob("../assets/img/*", {
  eager: true,
  query: "?url",
  import: "default",
});

// ======================================================
// IMAGENS
// ======================================================

const normalizarImagem = (imagem) => {
  if (!imagem) return "";

  const valor = String(imagem).trim();

  if (
    !valor ||
    valor === "null" ||
    valor === "undefined"
  ) {
    return "";
  }

  const nomeArquivo = valor
    .split("/")
    .pop()
    ?.split("?")[0];

  const caminhoLocal = Object.keys(imagensLocais).find(
    (arquivo) =>
      arquivo.split("/").pop()?.toLowerCase() ===
      nomeArquivo?.toLowerCase()
  );

  if (caminhoLocal) {
    return imagensLocais[caminhoLocal];
  }

  if (/^(https?:\/\/|data:|blob:)/i.test(valor)) {
    try {
      const url = new URL(valor);

      if (
        url.hostname === "localhost" ||
        url.hostname === "127.0.0.1"
      ) {
        return `${API_ORIGIN}${url.pathname}${url.search}`;
      }

      return valor;
    } catch {
      return "";
    }
  }

  if (valor.startsWith("/")) {
    return `${API_ORIGIN}${valor}`;
  }

  return `${API_ORIGIN}/${valor.replace(/^\/+/, "")}`;
};

const imagemProduto = computed(() => {
  const imagem =
    props.produto?.imagem_url ||
    props.produto?.foto_url ||
    props.produto?.imagem ||
    props.produto?.foto ||
    props.produto?.image ||
    props.produto?.image_url ||
    props.produto?.foto_produto ||
    "";

  return normalizarImagem(imagem);
});

watch(
  () => [props.produto, imagemProduto.value],
  () => {
    erroImagem.value = false;
  }
);

// ======================================================
// AUTENTICAÇÃO
// ======================================================

const obterToken = () => {
  return localStorage.getItem("token");
};

// ======================================================
// IDENTIFICADOR DO PRODUTO
// ======================================================

const obterIdProduto = (produto) => {
  return (
    produto?.idProduto ??
    produto?.produto?.idProduto ??
    produto?.produto?.id ??
    produto?.id ??
    null
  );
};

// ======================================================
// CONSULTAR HISTÓRICO DA CONTA
// ======================================================

const carregarHistoricoCompras = async (token) => {
  const resposta = await fetch(`${API_URL}/compras/`, {
    method: "GET",
    headers: {
      Authorization: `Bearer ${token}`,
      "Content-Type": "application/json",
    },
  });

  if (resposta.status === 401 || resposta.status === 403) {
    throw new Error(
      "Sua sessão expirou. Entre novamente na sua conta."
    );
  }

  if (!resposta.ok) {
    throw new Error(
      "Não foi possível consultar seu histórico de compras."
    );
  }

  const dados = await resposta.json();

  if (Array.isArray(dados)) {
    return dados;
  }

  if (Array.isArray(dados.results)) {
    return dados.results;
  }

  if (Array.isArray(dados.compras)) {
    return dados.compras;
  }

  return [];
};

// ======================================================
// LOCALIZAR PRODUTO NO HISTÓRICO
// ======================================================

const localizarCompraAnterior = (compras, idProduto) => {
  const comprasOrdenadas = [...compras].sort((a, b) => {
    const dataA = new Date(
      a.criado_em || a.data || 0
    ).getTime();

    const dataB = new Date(
      b.criado_em || b.data || 0
    ).getTime();

    return dataB - dataA;
  });

  for (const compra of comprasOrdenadas) {
    if (
      compra.status === "cancelado" ||
      compra.status === "cancelada"
    ) {
      continue;
    }

    const itens =
      compra.itens ||
      compra.itens_compra ||
      compra.produtos ||
      [];

    if (!Array.isArray(itens)) continue;

    for (const item of itens) {
      const idItem =
        item.idProduto ??
        item.produto_id ??
        item.produto?.idProduto ??
        item.produto?.id;

      if (String(idItem) === String(idProduto)) {
        return {
          item,
          compra,
        };
      }
    }
  }

  return null;
};

// ======================================================
// ADICIONAR AO CARRINHO
// ======================================================

const adicionarAoCarrinho = (produto, quantidade) => {
  let carrinho = [];

  try {
    const dados = JSON.parse(
      localStorage.getItem("carrinho") || "[]"
    );

    if (Array.isArray(dados)) {
      carrinho = dados;
    }
  } catch {
    carrinho = [];
  }

  const idProduto = obterIdProduto(produto);

  const itemExistente = carrinho.find(
    (item) =>
      String(
        item.idProduto ?? item.id
      ) === String(idProduto)
  );

  if (itemExistente) {
    itemExistente.quantidade =
      Number(itemExistente.quantidade || 1) +
      quantidade;
  } else {
    carrinho.push({
      ...produto,
      idProduto,
      quantidade,
    });
  }

  localStorage.setItem(
    "carrinho",
    JSON.stringify(carrinho)
  );

  window.dispatchEvent(
    new CustomEvent("carrinho-atualizado", {
      detail: { carrinho },
    })
  );
};

// ======================================================
// COMPRAR NOVAMENTE
// ======================================================

const comprarNovamente = async () => {
  if (!props.produto || carregando.value) return;

  const idProduto = obterIdProduto(props.produto);

  if (idProduto == null) {
    console.error(
      "Produto sem identificador:",
      props.produto
    );
    return;
  }

  const token = obterToken();

  if (!token) {
    alert("Entre na sua conta para consultar suas compras anteriores.");
    router.push({ name: "login" });
    return;
  }

  carregando.value = true;

  try {
    // O histórico é consultado no backend.
    const compras = await carregarHistoricoCompras(token);

    // Confirma que o produto pertence ao histórico da conta.
    const compraAnterior = localizarCompraAnterior(
      compras,
      idProduto
    );

    if (!compraAnterior) {
      alert(
        "Este produto não foi encontrado no histórico de compras da sua conta."
      );
      return;
    }

    const quantidadeAnterior = Number(
      compraAnterior.item.quantidade || 1
    );

    const quantidade = (
      Number.isInteger(quantidadeAnterior) &&
      quantidadeAnterior > 0
    )
      ? quantidadeAnterior
      : 1;

    // Adiciona ao carrinho atual.
    adicionarAoCarrinho(
      props.produto,
      quantidade
    );

    await router.push({
      name: "carrinho",
    });

  } catch (error) {
    console.error(
      "Erro ao comprar novamente:",
      error
    );

    alert(
      error.message ||
      "Não foi possível realizar esta operação."
    );

  } finally {
    carregando.value = false;
  }
};
</script>

<template>
  <button
    type="button"
    class="comprar-novamente"
    :disabled="carregando"
    @click.stop="comprarNovamente"
  >
    <div class="produto-mini-imagem">
      <img
        v-if="imagemProduto && !erroImagem"
        :src="imagemProduto"
        :alt="produto.nome || 'Produto da Padaria Martins'"
        loading="lazy"
        @error="erroImagem = true"
      />

      <div
        v-else
        class="imagem-placeholder-padaria"
        aria-label="Imagem padrão da Padaria Martins"
      >
        <div class="placeholder-detalhe">
          <i class="fa-solid fa-wheat-awn"></i>
        </div>

        <i class="fa-solid fa-bread-slice placeholder-pao"></i>

        <span>PADARIA</span>
        <small>MARTINS</small>
      </div>
    </div>

    <span class="icone-carrinho">
      <i
        class="fa-solid"
        :class="carregando ? 'fa-spinner fa-spin' : 'fa-cart-plus'"
      ></i>
    </span>

    <span class="texto-botao">
      <strong>
        {{ carregando ? "Consultando compra..." : "Comprar novamente" }}
      </strong>

      <small>
        {{ carregando ? "Aguarde um momento" : "Adicionar ao carrinho" }}
      </small>
    </span>

    <i class="fa-solid fa-arrow-right seta"></i>
  </button>
</template>

<style scoped>
.produto-mini-imagem {
  width: 66px;
  height: 66px;
  min-width: 66px;
  overflow: hidden;
  border-radius: 15px;
  background: #f5eadb;
  display: flex;
  align-items: center;
  justify-content: center;
}

.produto-mini-imagem img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

.imagem-placeholder-padaria {
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  position: relative;
  overflow: hidden;
  background: linear-gradient(145deg, #f7eee2, #e8d3b5);
  color: #5e3023;
}

.placeholder-detalhe {
  position: absolute;
  top: -9px;
  right: -5px;
  font-size: 35px;
  color: #b89764;
  opacity: 0.35;
  transform: rotate(25deg);
}

.placeholder-pao {
  font-size: 25px;
  color: #8c5b32;
  margin-bottom: 3px;
}

.imagem-placeholder-padaria span {
  font-size: 8px;
  font-weight: 800;
  letter-spacing: 2px;
}

.imagem-placeholder-padaria small {
  font-size: 8px;
  font-weight: 600;
  letter-spacing: 2px;
  color: #a47b49;
}
</style>
