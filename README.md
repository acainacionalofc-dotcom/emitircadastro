# Ficha Cadastral - Bradesco Saúde

Ferramenta interna para gerar ficha cadastral (nome, CPF, data de nascimento,
e-mail, telefone e plano de saúde), com data de emissão automática e
exportação em PDF com a logo da Bradesco Saúde.

## Estrutura

```
.
├── index.html    (aplicação completa: HTML + CSS + JS em um único arquivo)
└── README.md
```

Não há dependências de build — é um site estático puro. O `index.html` já
carrega as bibliotecas de geração de PDF (html2canvas e jsPDF) via CDN.

## Como subir no GitHub

1. Crie um repositório novo no GitHub (pode ser privado, recomendado por ter
   dados de clientes envolvidos no uso da ferramenta).
2. Na pasta deste projeto, rode:

```bash
git init
git add .
git commit -m "Ficha cadastral Bradesco Saúde"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/NOME_DO_REPO.git
git push -u origin main
```

Troque `SEU_USUARIO` e `NOME_DO_REPO` pelos dados do seu repositório.

## Como colocar no ar na Vercel

**Opção A — pelo site (mais simples):**
1. Acesse https://vercel.com e faça login (pode usar a conta do GitHub).
2. Clique em **Add New → Project**.
3. Selecione o repositório que você acabou de subir.
4. Em "Framework Preset", deixe como **Other** (ou "Static Site") — não
   precisa configurar build command nem output directory, pois é HTML puro.
5. Clique em **Deploy**.
6. Em poucos segundos a Vercel gera uma URL pública, tipo
   `https://nome-do-repo.vercel.app`.

**Opção B — pelo terminal (Vercel CLI):**
```bash
npm install -g vercel
vercel login
vercel
```
Siga as perguntas do assistente (aceite as opções padrão) e a CLI já publica
o projeto e devolve a URL.

## Observações de segurança

- A ficha é preenchida e o PDF é gerado **inteiramente no navegador** — nenhum
  dado (nome, CPF, etc.) é enviado para nenhum servidor, nem mesmo para a
  Vercel. A Vercel só hospeda o arquivo estático.
- Como a ferramenta lida com dados pessoais de clientes (CPF, e-mail,
  telefone), recomenda-se manter o repositório e o projeto na Vercel como
  **privados**, restringindo o acesso à URL apenas a quem precisa usá-la.
