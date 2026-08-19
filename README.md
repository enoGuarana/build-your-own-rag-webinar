# Build Your Own RAG

Repositorio simples para demonstrar um pipeline RAG no final do webinar.

## Ideia

RAG significa *Retrieval-Augmented Generation*.

Em vez de pedir para o modelo responder apenas com o que ele ja sabe, buscamos primeiro trechos relevantes em uma base de documentos. Depois usamos esses trechos como contexto para montar uma resposta.

Fluxo do exemplo:

```text
Documentos -> Chunks -> Vetores -> Busca -> Contexto -> Prompt
```

Para deixar a demo leve e previsivel, este repo usa TF-IDF + similaridade de cosseno em memoria. Isso evita chave de API, banco externo e download de modelo.

Depois do webinar, o mesmo fluxo pode evoluir para embeddings semanticos e um banco vetorial como Chroma, FAISS ou pgvector.

## O que tem neste repo

```text
.
â”œâ”€â”€ build_your_own_rag.ipynb
â”œâ”€â”€ requirements.txt
â””â”€â”€ data/
    â”œâ”€â”€ arquitetura_rag.txt
    â”œâ”€â”€ chunking_retrieval.txt
    â”œâ”€â”€ governanca_dados.txt
    â”œâ”€â”€ politica_acesso.txt
    â””â”€â”€ soberania_dados.txt
```

Os arquivos em `data/` sao sinteticos e servem apenas para o workshop.

## Como rodar

1. Abra o notebook `build_your_own_rag.ipynb`.
2. Rode as celulas de cima para baixo.
3. Observe quais fontes sao recuperadas para cada pergunta.

Tambem e possivel instalar antes pelo terminal:

```bash
pip install -r requirements.txt
```

## Roteiro rapido para apresentacao

1. Mostre a pasta `data/` e explique que ela representa a base de conhecimento.
2. Rode a etapa de chunking e mostre que documentos longos viram trechos menores.
3. Rode a etapa de vetorizacao e explique que cada chunk vira uma representacao numerica.
4. FaÃ§a uma pergunta e mostre os chunks recuperados.
5. Mostre o prompt final com pergunta, contexto e fontes.
6. Rode o `Hit@k` e explique que RAG tambem precisa ser avaliado.
7. Encerre propondo o desafio: mudar `CHUNK_SIZE` e `TOP_K` e comparar resultados.

## O que voce vai construir

- Carregamento de documentos `.txt`.
- Divisao dos textos em chunks.
- Criacao de vetores com TF-IDF.
- Busca por similaridade de cosseno.
- Montagem de um prompt com contexto recuperado.
- Avaliacao simples com `Hit@k`.

## Desafio do webinar

Depois de rodar o exemplo, altere:

- `CHUNK_SIZE`: teste `300`, `500` e `900`.
- `TOP_K`: teste `1`, `3` e `5`.

Responda:

- Qual tamanho de chunk trouxe melhores fontes?
- Qual `top_k` equilibrou cobertura e ruido?
- Em qual pergunta o retrieval falhou?
- O problema estava nos dados, no chunking ou no ranking?
- O que mudaria ao trocar TF-IDF por embeddings semanticos?
- O que voce mudaria antes de levar isso para producao?

## Observacao

Este exemplo nao chama um LLM automaticamente. A ideia e deixar claro o funcionamento do RAG antes da geracao final.

Depois do retrieval, o notebook monta um prompt pronto. Esse prompt pode ser enviado para qualquer LLM, local ou via API.

