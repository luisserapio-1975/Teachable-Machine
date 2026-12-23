# Visão IA — Classificador por Webcam

Aplicação web que utiliza o modelo de visão computacional exportado pelo **Teachable Machine** para classificar imagens captadas pela webcam, diretamente no navegador.

A interface está organizada em duas áreas principais:

1. **Webcam** — pré-visualização da câmara, com controlos para iniciar e parar a captura.
2. **Resultado** — classe mais provável, percentagem de confiança e probabilidades de todas as classes do modelo.

## Modelo incluído

Os ficheiros fornecidos foram integrados em `public/model/`:

- `model.json` — arquitetura do modelo TensorFlow.js.
- `weights.bin` — pesos treinados.
- `metadata.json` — metadados e nomes das classes.

Informação identificada nos metadados:

- Nome do modelo: `Embedded Image`
- Entrada: imagem em escala de cinzentos, 96 × 96 píxeis.
- Número de classes: 7.
- Classes:
  - `UM`
  - `DOIS`
  - `TRES`
  - `ERRADO_VOLTAR_A_TRAS`
  - `CORRETO_PROSSEGUIR`
  - `DIREITA >`
  - `ESQUERDA <`

A aplicação carrega estes ficheiros localmente através da biblioteca `@teachablemachine/image`. Não é necessário treinar novamente o modelo.

## Requisitos

- Node.js 18 ou superior (recomendado).
- npm.
- Navegador moderno com suporte para webcam.
- Permissão para aceder à câmara.

## Executar localmente

1. Descompacte o repositório.
2. Abra um terminal na pasta do projeto.
3. Instale as dependências:

   ```bash
   npm install
   ```

4. Inicie o servidor de desenvolvimento:

   ```bash
   npm run dev
   ```

5. Abra no navegador o endereço indicado pelo Vite (normalmente `http://localhost:5173`).
6. Clique em **Iniciar câmara** e autorize o acesso à webcam.

## Criar versão de produção

```bash
npm run build
```

Os ficheiros finais serão gerados na pasta `dist/`.

Para testar a versão de produção localmente:

```bash
npm run preview
```

## Publicar no GitHub

Crie um repositório vazio no GitHub e, na pasta do projeto, execute:

```bash
git init
git add .
git commit -m "Initial webcam classifier application"
git branch -M main
git remote add origin https://github.com/SEU_UTILIZADOR/SEU_REPOSITORIO.git
git push -u origin main
```

Substitua `SEU_UTILIZADOR/SEU_REPOSITORIO` pelo endereço do seu repositório.

### Publicar com GitHub Pages

A aplicação pode ser publicada no GitHub Pages através de GitHub Actions. Como o projeto usa Vite, será necessário configurar o `base` no `vite.config.js` para o nome do repositório (por exemplo, `/nome-do-repositorio/`) e adicionar um workflow de deploy. Para um primeiro teste, também pode publicar a pasta `dist` num serviço de hosting estático que suporte aplicações Vite.

## Estrutura

```text
teachable-machine-web/
├── public/
│   └── model/
│       ├── metadata.json
│       ├── model.json
│       └── weights.bin
├── src/
│   ├── main.js
│   └── style.css
├── index.html
├── package.json
└── README.md
```

## Funcionamento

- O modelo é carregado quando a página inicia.
- A webcam só é ativada depois da ação explícita do utilizador.
- A imagem do elemento de vídeo é enviada ao modelo para previsão em tempo real.
- As classes são ordenadas pela probabilidade, da maior para a menor.
- A classe com maior probabilidade é destacada na área de resultado.
- Ao parar a câmara, as faixas de captura são desligadas.

## Privacidade e permissões

A inferência é executada no navegador com TensorFlow.js. O código desta aplicação não envia imagens da webcam para um servidor. O acesso à câmara depende da autorização do utilizador e, fora de `localhost`, os navegadores normalmente exigem HTTPS.

## Notas

- A confiança apresentada é a probabilidade devolvida pelo modelo, não uma garantia de correção.
- A qualidade da classificação depende das imagens usadas no treino, da iluminação, do enquadramento e das condições de utilização.
- Os nomes das classes foram mantidos conforme os metadados fornecidos.

# Aplicação criada por Luis Serápio
