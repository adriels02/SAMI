# SAMI: Sistema de Apoio à Manutenção Industrial

O SAMI responde a perguntas em linguagem natural sobre a manutenção de máquinas industriais, com base nos manuais técnicos em PDF enviados pelos usuários. Em vez de procurar uma informação página por página, a pessoa pergunta e recebe uma resposta apoiada nos trechos relevantes do manual.

O projeto nasceu como projeto de extensão no IFPE, Campus Paulista, e se tornou o Trabalho de Conclusão de Curso de [Adriel Leite da Silva](https://github.com/adriels02) e [Hilda Miranda](https://github.com/HildaMiranda00) em 2025. **[Leia o TCC](https://repositorio.ifpe.edu.br/items/4be90567-2adf-4a44-8e4b-7078f7c652d1).**

> **In English:** SAMI is a Django web app that answers questions about industrial machinery using Retrieval-Augmented Generation (RAG) over PDF manuals, with LangChain, FAISS, and the OpenAI API. It was the undergraduate thesis of Adriel Leite da Silva and Hilda Miranda at IFPE, Brazil.

## Funcionalidades

- **Consulta geral:** o modelo identifica, pelo título, qual manual a pergunta menciona.
- **Consulta com seleção de manual:** o usuário escolhe o documento antes de perguntar.
- **Gestão de manuais:** envio, listagem e exclusão de arquivos PDF.
- **Contas de usuário:** cadastro e login por e-mail e senha.

## Como funciona

```mermaid
flowchart LR
    A[Pergunta] --> B{Manual selecionado?}
    B -- Não --> C[LLM escolhe o manual pelo título]
    B -- Sim --> D[Extração do texto do PDF]
    C --> D
    D --> E[Divisão em trechos]
    E --> F[Embeddings]
    F --> G[Índice FAISS]
    G --> H[Trechos mais próximos da pergunta]
    H --> I[LLM gera a resposta]
```

1. O PyPDF2 extrai o texto do PDF.
2. O LangChain divide o texto em trechos de até cerca de 1.500 caracteres, com sobreposição de até 300 para preservar o contexto entre eles.
3. Cada trecho vira um embedding e entra em um índice vetorial FAISS.
4. Os trechos mais próximos da pergunta são enviados ao modelo, que gera a resposta.

O fluxo está em [`sami/maintenance/views.py`](sami/maintenance/views.py).

## Tecnologias

| Camada | Tecnologias |
|---|---|
| Backend | Python, Django 5 |
| IA | LangChain, API da OpenAI (`gpt-3.5-turbo-instruct` e `text-embedding-ada-002`) |
| Busca vetorial | FAISS |
| Leitura de PDF | PyPDF2 |
| Banco de dados | SQLite |
| Interface | Templates Django, HTML, CSS e JavaScript |

## Resultados

O TCC avaliou o sistema com 30 perguntas:

| Avaliação | Acurácia | F1 |
|---|---|---|
| Manual | 70,0% | 82,3% |
| Por GPT-4o | 66,6% | 80,0% |

A similaridade semântica com as respostas de referência foi de 80,5%. A correspondência exata foi de 0%, pois o modelo reescreve o conteúdo em vez de copiá-lo. O dataset e os scripts de avaliação não estão neste repositório.

Também testamos o Llama 3 localmente. Ele era lento e travava o sistema, e a versão menor errava perguntas simples. Por isso, adotamos a API da OpenAI.

## Como executar

Você precisa do Python 3.11 e de uma [chave da API da OpenAI](https://platform.openai.com/api-keys). As consultas geram custos na sua conta da OpenAI.

1. Clone o repositório e crie um ambiente virtual:

   ```bash
   git clone https://github.com/adriels02/SAMI.git
   cd SAMI
   python -m venv venv
   ```

2. Ative o ambiente:

   ```bash
   venv\Scripts\activate         # Windows
   source venv/bin/activate      # Linux e macOS
   ```

3. Instale as dependências da aplicação:

   ```bash
   pip install Django==5.0.6 PyPDF2==3.0.1 langchain==0.3.4 langchain-community==0.3.2 langchain-core==0.3.12 langchain-openai==0.2.3 langchain-text-splitters==0.3.0 openai==1.52.2 httpx==0.27.0 faiss-cpu==1.9.0 numpy==1.26.4 tiktoken==0.7.0 pydantic==2.8.2
   ```

   O `requirements.txt` registra o ambiente completo de desenvolvimento e inclui bibliotecas pesadas que a aplicação não usa, como PyTorch e Transformers.

4. Em `sami/maintenance/views.py`, troque `OpenAIEmbeddings(openai_api_key="OPENAI_API_KEY")` por `OpenAIEmbeddings()`. Sem essa mudança, a chave do ambiente é ignorada e as consultas falham.

5. Defina a chave como variável de ambiente:

   ```bash
   $env:OPENAI_API_KEY="sua-chave"       # PowerShell
   export OPENAI_API_KEY="sua-chave"     # Linux e macOS
   ```

6. Crie o banco de dados e inicie o servidor:

   ```bash
   cd sami
   python manage.py migrate
   python manage.py runserver
   ```

7. Crie sua conta em <http://localhost:8000/management/register/>, faça login e envie um manual em PDF.

## Estrutura

```text
sami/
├── maintenance/   # manuais, consultas e fluxo de RAG
├── management/    # cadastro e login
├── sami/          # configurações do Django
├── templates/     # páginas HTML
└── manage.py
```

## Limitações conhecidas

- O índice FAISS é refeito a cada pergunta, o que aumenta o tempo e o custo das consultas.
- O histórico não é mantido: cada pergunta é independente.
- PDFs digitalizados, sem texto selecionável, não são lidos, pois não há OCR.
- Os arquivos do tema AdminLTE não estão no repositório, então a interface aparece sem parte dos estilos.

As respostas podem conter erros. Confirme no manual original antes de executar qualquer procedimento de manutenção.

