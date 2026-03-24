# Engenharia de Prompt — laboratório prático (Groq + Jupyter)

Repositório de **estudo e experimentação** em **Engenharia de Prompt** (Prompt Engineering): uma trilha em **12 notebooks** que vai dos fundamentos de conversa com modelos de linguagem até técnicas avançadas de raciocínio guiado e tarefas de texto (resumir, transformar, analisar). As chamadas ao modelo usam a **API Groq** em Python.

> **Importante:** este projeto **não é um produto web** nem um serviço em produção — é um **ambiente didático** para aprender a desenhar prompts mais claros, previsíveis e úteis para cenários reais.

---

### O que é este projeto?

É um **portfólio de aprendizado aplicado** em **IA generativa**: explora como **instruir modelos de linguagem** para obter respostas melhores, mais alinhadas ao objetivo e em formatos que facilitem uso em negócios (listas, tabelas, passos, JSON quando fizer sentido).

### Qual problema isso ajuda a resolver?

Em empresas, o desafio não é só “ter acesso a IA”, e sim **obter saídas confiáveis e reutilizáveis** — por exemplo: resumir documentos, adaptar tom de voz, estruturar análises ou guiar o modelo por etapas. Este repositório mostra **competência prática** nesse desenho de instruções (prompts) e na **iteração** sobre exemplos.

### O que fica demonstrado aqui?

- **Pensamento orientado a resultado:** prompts pensados para tarefas concretas (não só perguntas soltas).
- **Organização didática:** progressão do básico ao avançado em módulos numerados.
- **Uso responsável de credenciais:** orientação a variáveis de ambiente e `.env` (ver seção de segurança).
- **Familiaridade com ecossistema de IA aplicada:** integração com API Groq em ambiente de laboratório Jupyter.

### Stack

| Camada | Tecnologia |
|--------|------------|
| Linguagem | Python |
| Ambiente interativo | JupyterLab |
| Cliente LLM | [`groq`](https://github.com/groq/groq-python) (SDK oficial) |
| Configuração local | `python-dotenv` (arquivo `.env`) |
| Modelo usado nos notebooks | `openai/gpt-oss-120b` (via Groq) |

Dependências declaradas em [`requirements.txt`](requirements.txt): `python-dotenv`, `jupyterlab`, `groq`.

### Arquitetura (visão geral)

```mermaid
flowchart LR
  dev[Desenvolvedor]
  jlab[JupyterLab]
  nb[Notebooks 01 a 12]
  dotenv[python-dotenv / .env]
  groqAPI[Groq API]
  dev --> jlab --> nb
  nb --> dotenv
  nb --> groqAPI
```

Cada notebook costuma: carregar `GROQ_API` do ambiente, instanciar `Groq`, montar mensagens (`system` / `user` / `assistant` quando aplicável) e chamar o endpoint de chat completions.

### Pré-requisitos

- **Python** 3.10 ou superior recomendado (versão mínima não está fixada no repositório).
- Conta e **chave de API** na [Groq](https://console.groq.com/).

### Instalação e execução

**1. Clonar o repositório e entrar na pasta**

```bash
cd langchain-eng-prompt
```

**2. Criar e ativar ambiente virtual**

Windows (PowerShell):

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

macOS / Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

**3. Instalar dependências**

```bash
pip install -r requirements.txt
```

**4. Configurar a chave da API**

Na **raiz do projeto**, crie um arquivo `.env` (não versionado — já contemplado no [`.gitignore`](.gitignore)):

```env
GROQ_API=sua_chave_aqui
```

Os notebooks leem a variável **`GROQ_API`** com `os.environ.get("GROQ_API")`. Use exatamente esse nome para evitar erros de autenticação.

**5. Subir o JupyterLab**

```bash
jupyter lab
```

Abra os notebooks na ordem numérica (`01` → `12`) e execute as células de cima para baixo.

### Mapa da trilha (notebooks)

| Arquivo | Tema |
|---------|------|
| [`01-roles.ipynb`](01-roles.ipynb) | Papéis (`system` / `user` / `assistant`) e definição de comportamento |
| [`02-params.ipynb`](02-params.ipynb) | Parâmetros de geração (ex.: temperatura, `top_p`, limites de tokens) |
| [`03-boas_praticas.ipynb`](03-boas_praticas.ipynb) | Boas práticas de escrita de prompt (clareza, delimitadores, formato) |
| [`04-output_estruturado.ipynb`](04-output_estruturado.ipynb) | Saídas mais previsíveis (listas, tabelas, estrutura) |
| [`05-condicoes.ipynb`](05-condicoes.ipynb) | Lógica condicional / adaptação por contexto no prompt |
| [`06-few_shot.ipynb`](06-few_shot.ipynb) | Zero-shot, one-shot e few-shot |
| [`07-steps.ipynb`](07-steps.ipynb) | Raciocínio em uma ou várias etapas |
| [`08-cot.ipynb`](08-cot.ipynb) | Chain-of-Thought (CoT) em cenários aplicados |
| [`09-sumarizacao.ipynb`](09-sumarizacao.ipynb) | Sumarização e formatos estruturados (ex.: JSON) |
| [`10-texto_complemento.ipynb`](10-texto_complemento.ipynb) | Expansão / complemento de texto e conteúdo mais denso |
| [`11-transformacao_texto.ipynb`](11-transformacao_texto.ipynb) | Transformação de texto (estilo, formato, reescrita) |
| [`12-analise_textual.ipynb`](12-analise_textual.ipynb) | Análise textual com apoio do modelo |

### Segurança e boas práticas

- **Nunca commite** chaves, tokens ou `.env` no Git.
- **Não armazene segredos** em arquivos de documentação (`.md`) nem em notebooks versionados.
- Se uma chave vazar, **revogue e gere outra** no painel da Groq.
- O [`.gitignore`](.gitignore) já ignora `.env`, ambientes virtuais e artefatos comuns de Jupyter; mantenha esse padrão ao adicionar novos arquivos sensíveis.

### Solução de problemas

| Sintoma | O que verificar |
|---------|-----------------|
| Erro de autenticação / 401 | `GROQ_API` definida no `.env` ou no shell; nome da variável idêntico ao dos notebooks |
| `ModuleNotFoundError` | Virtualenv ativo e `pip install -r requirements.txt` executado no mesmo ambiente |
| Kernel “errado” no Jupyter | Selecionar o kernel do venv onde o `jupyterlab` foi instalado |
