# RAG na prática

Material da live de 16/12/2026 da PosTech IA para Devs.

Vamos construir um aplicativo de IA que responde sobre as políticas internas da Lumina, uma empresa fictícia, e cita o arquivo de onde tirou a resposta.

[Abrir o notebook no Colab](https://colab.research.google.com/github/adeborafernandes/live-16-12-26/blob/main/live_rag.ipynb)

## Antes de começar

Você precisa de uma conta Google. Nada é instalado no seu computador.

1. Entre em [aistudio.google.com](https://aistudio.google.com) e crie uma chave de API.
2. Abra o notebook no Colab.
3. No menu **Secrets** (ícone de chave, à esquerda), crie o segredo `GEMINI_API_KEY` com a sua chave e ative o acesso do notebook.
4. Rode as células na ordem, com Shift + Enter.

Aviso: a chave é uma senha. Não cole numa célula e não publique. No plano gratuito, o Google pode usar o que você envia para melhorar os produtos dele, então use só documentos fictícios.

## O que tem aqui

| Arquivo | O que é |
|---|---|
| `live_rag.ipynb` | O passo a passo da aula, com explicação antes de cada célula |
| `documentos/` | As políticas da Lumina. O cabeçalho de cada uma diz se está vigente |
| `requirements.txt` | As versões das bibliotecas |

## O fluxo

Preparar: ler os documentos, dividir em chunks, gerar os embeddings e guardar no banco vetorial.

Perguntar: gerar o embedding da pergunta, buscar os chunks mais próximos, montar o prompt com eles e pedir a resposta ao modelo.

## Glossário

| Termo | O que é |
|---|---|
| LLM | Modelo de linguagem, que gera texto. Aqui, o Gemini |
| Prompt | O texto enviado ao modelo |
| Contexto | A informação que vai no prompt junto da pergunta |
| RAG | Buscar informação em uma base e entregar ao modelo antes de ele responder |
| Chunk | Um pedaço de documento |
| Embedding | Lista de números que representa o sentido de um texto |
| Banco vetorial | Banco que guarda embeddings e encontra os mais próximos |
| Top-k | Quantos chunks a busca devolve |
| Metadado | Informação sobre o chunk, como o arquivo de origem |

## Para aprofundar

Busca híbrida (palavra e sentido), *reranking*, frameworks como LangChain e LlamaIndex, e avaliação contínua com um conjunto maior de perguntas.
