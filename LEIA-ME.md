# ModaClick — Plataforma de moda com IA

## O que tem nesta pasta

| Arquivo | Para que serve |
|---|---|
| `index.html` | O site inteiro: Início, **Roupas**, **Moda Click IA** e **Provador Virtual** |
| `api/chat.js` | Backend do chat Moda Click IA. Guarda a chave do Gemini em segredo |
| `api/_conhecimento-moda.js` | **O que a Moda Click IA sabe de moda.** É aqui que vocês a treinam |
| `api/provador-hf.js` | Backend da **IA gratuita** do provador (Hugging Face), usado no site publicado |
| `api/provador.js` | (Opcional, pago) Backend do provador pela FASHN |
| `package.json` / `vercel.json` | Dizem à Vercel para instalar a biblioteca do Hugging Face e dar até 5 minutos por geração |
| `servidor-local.mjs` | (Opcional) Roda o site e os backends no seu computador |
| `ferramentas/baixar-fotos.mjs` | (Opcional) Baixa as fotos do catálogo para a pasta `img/` |
| `.env.example` | Modelo das variáveis secretas (nunca coloque chaves reais aqui) |

## Como as três áreas conversam
- **Roupas → Provador:** o botão **➕ Adicionar ao look** leva a peça para o Provador Virtual.
- **Roupas → IA:** o botão "O que combina com ela?" faz essa pergunta para a Moda Click IA.
- **IA → Provador:** a IA recomenda peças do catálogo, e cada uma tem o botão "Experimentar".

---

## Moda Click IA: como ela funciona e como treinar

### O que ela faz
- Monta **looks completos** (parte de cima + parte de baixo, ou peça única, mais jaqueta e acessórios) só com peças do catálogo.
- Cada look aparece como um cartão com as fotos e o botão **👗 Provar este look**, que leva todas as peças de uma vez para o Provador Virtual.
- Ela sabe o que já está no Provador: peça "Complete o look que montei no provador" e ela sugere o que falta.
- Se a pessoa contar que tem uma peça própria ("tenho uma calça jeans preta"), a IA monta o look em volta dela.
- Depois de cada resposta aparecem botões de próximos pedidos ("Mais arrumado", "Sem vestido"…).

### Se a IA não responder
- Ao abrir o chat, um aviso no topo diz se a IA está **conectada** (verde) ou **desconectada** (amarelo), e por quê: arquivo `api/chat.js` faltando, chave `GEMINI_API_KEY` faltando, chave errada etc.
- Para conferir à mão, abra `https://SEU-SITE.vercel.app/api/chat` no navegador: aparece `"chave": true` quando a chave está configurada (a chave nunca aparece).
- Se uma resposta falhar, o erro aparece na conversa com um **Detalhe técnico**, e o chat responde no **🧪 Modo de teste · sem IA**: sugestões montadas com regras simples a partir das palavras da pergunta (ocasião, cores, peças citadas, look do Provador). Serve para testar as perguntas prontas, os cartões e o "Provar este look". Ele não é a IA.
- Os modelos novos do Gemini "pensam" antes de responder, e esse raciocínio gasta o mesmo limite do texto. Por isso o limite é 32.768 e o raciocínio fica no nível "baixo" (mais rápido).

### Como treinar
A IA não é "retreinada" do zero: ela aprende pelo que lê antes de cada resposta. Tudo isso está em **`api/_conhecimento-moda.js`**, em português simples, dividido em partes:

| Parte | O que ensinar ali |
|---|---|
| `PERSONALIDADE` | Jeito de falar da consultora |
| `ESTILOS` | O que significa cada estilo do catálogo |
| `OCASIOES` | O que usar em cada ocasião (festa, escola, entrevista…) |
| `CORES` | Quais cores combinam |
| `MONTAGEM` | Como montar um look e o que o catálogo não tem |
| `REGRAS` | O que ela nunca pode fazer |
| `CONVERSA` | Como conduzir a conversa |
| `EXEMPLOS` | Pedidos com a resposta ideal: **a forma mais forte de ensinar** |

**Para melhorar a IA:**
1. Testem várias perguntas no site e anotem as respostas ruins.
2. Para cada uma, escrevam a regra que faltou (ex.: em `OCASIOES`) ou um **exemplo** novo com a resposta ideal.
3. Enviem o arquivo para o GitHub, dentro da pasta `api`. A Vercel publica sozinha em cerca de 1 minuto.
4. Cliquem em **Nova conversa** e testem de novo.

Cuidados:
- Nos exemplos, usem só IDs que existem no catálogo (ex.: `cam-01`).
- Não apaguem as crases ( ` ) nem as vírgulas entre os exemplos.
- Peças novas no catálogo (`index.html`) entram na IA automaticamente.

---

## Provador Virtual: look completo com IA

### Como funciona para o cliente
1. Na página de uma roupa, ele clica em **➕ Adicionar ao look**. A peça vai para o espaço certo:
   - **Parte de cima:** camisetas, blusas, jaquetas, casacos
   - **Parte de baixo:** calças, saias
   - **Peça única:** vestidos, macacões, conjuntos (substitui cima e baixo)
2. Também dá para colocar **fotos próprias de roupas** em cada espaço (📷 câmera ou 🖼️ galeria).
3. Ele envia a **foto da pessoa**, tirada na hora ou da galeria.
4. Marca a autorização e clica em **✨ GERAR MEU LOOK**.
5. A IA aplica **uma peça de cada vez** na foto: primeiro a **parte de baixo**, depois a **parte de cima** sobre esse resultado. Se for peça única, só ela.
6. No resultado: comparação **antes e depois** (deslizar ou lado a lado), **Salvar imagem**, **Trocar ou adicionar peças**, **Gerar novamente** e **Descartar minhas fotos**.

O botão **🪄 Experimentar com IA** abre uma janela para provar **uma peça só**, bem rápido. De lá, **➕ Montar look completo** leva a peça (e a foto) para o Provador.

Acessórios (bolsas, óculos, joias) não entram no provador.

### As IAs usadas (escolhidas em "Como juntar as fotos?")
| Opção | Precisa de quê | O que faz |
|---|---|---|
| 🤗 **IA gratuita** (padrão) | Nada (o token `HF_TOKEN` é opcional) | **Parte de cima → IDM-VTON** (`yisol/IDM-VTON`). **Calças, saias, vestidos e macacões → Leffa** (`franciszzj/Leffa`, modelo DressCode), que também redesenha as pernas, então a calça desce até o tornozelo. Se o Leffa estiver fora do ar, o site usa a OOTDiffusion (`levihsu/OOTDiffusion`). Nas calças e saias, o botão **"Testar com a OOTDiffusion"** gera a mesma peça na outra IA para comparar. No site publicado, quem chama a IA é o **servidor da Vercel** (`api/provador-hf.js`), porque esses espaços recusam chamadas feitas direto do navegador ("Failed to fetch"). Sem servidor, o site tenta pelo navegador. |
| 🖥️ **IA pelo servidor** | Chave paga `FASHN_API_KEY` na Vercel | FASHN, mais fiel à peça. Também aplica uma peça de cada vez. |
| 👀 **Teste sem IA** | Nada | Só mostra as fotos lado a lado, para testar a seleção. Não troca a roupa. |

**Limites da IA gratuita:**
- Pode ter **fila**, e a cota grátis de GPU é pequena. Um **token gratuito do Hugging Face** aumenta a cota: huggingface.co → Settings → Access Tokens → *Read*.
  - **Melhor jeito:** guardar na Vercel como `HF_TOKEN` (Settings → Environments → Production → **Redeploy**). Fica secreto e vale para todos.
  - Alternativa: colar no campo da opção IA gratuita. Fica salvo só naquele navegador.
  - ⚠️ **Nunca coloque o token no `index.html`**: o site e o repositório são públicos.
- Os espaços são públicos e de terceiros: se um sair do ar, aquela parte para até ele voltar.
- **Parte de baixo e vestidos** funcionam melhor com foto de **corpo inteiro**, de frente e em pé.
- **Vestidos e macacões:** a foto precisa mostrar a pessoa **da cabeça aos pés**, com os braços soltos. Se as pernas ou os pés estiverem cortados, a IA não tem onde desenhar a parte de baixo do vestido.
- **Calças, saias e vestidos:** prefira a pessoa **calçada** na foto. Para o Leffa, pé descalço conta como perna, e os pés podem sair borrados.
- A foto da peça faz diferença: **vestido sozinho, de frente e em fundo liso** dá resultado bem melhor que a foto de uma modelo usando o vestido.
- Cada peça leva de 30 segundos a alguns minutos. Um look com 2 peças leva o dobro.

> ⚠️ **Na prévia de arquivos do Claude, a IA não funciona**: ela bloqueia conexões externas. Use o site publicado (Vercel) ou abra o `index.html` no navegador.

**Dica para apresentações:** gere os looks **antes** e guarde com **Salvar imagem**. Se houver fila na hora, vocês já têm os resultados.

### 🎤 Modo apresentação (sem gastar créditos)
Fica em **#/apresentacao** (link "🎤 Modo apresentação" no rodapé). Tem três opções:

| Opção | O que acontece | Quando usar |
|---|---|---|
| ⚪ **Desligado** | A IA funciona ao vivo (gasta créditos ou cota) | Professores e visitantes |
| 🎬 **Preparar** | A IA funciona ao vivo **e cada look gerado fica guardado** neste navegador | Antes da apresentação |
| 🎤 **Apresentar (alunos)** | O site **não chama a IA**: mostra só os looks guardados, na hora | Apresentação para os alunos |

Passo a passo:
1. Escolham **🎬 Preparar** e gerem os looks no Provador ou no "Experimentar com IA", com as fotos dos modelos (só de quem autorizou).
2. Se a apresentação for em outro computador: **⬇️ Baixar arquivo dos looks** e, no outro computador, **⬆️ Carregar arquivo**.
3. Na hora, escolham **🎤 Apresentar**. No Provador aparecem os **looks preparados** e os **modelos preparados**. A mesma foto com as mesmas peças mostra o resultado salvo. Um look que não foi preparado mostra um aviso e **não** chama a IA.
4. Com professores e visitantes, voltem para **⚪ Desligado**.
5. Depois, **🗑️ Apagar todos** para tirar as fotos do navegador.

O resultado aparece com o selo "🎤 Look preparado antes com IA" e a data em que foi gerado: o site não finge que está gerando ao vivo. Os looks ficam só naquele navegador (não vão para o servidor) e não funcionam em janela anônima.

### Privacidade
- As fotos só são enviadas depois que a pessoa marca a **autorização**.
- O ModaClick **não salva** as fotos: elas ficam só na memória da página, e "Descartar minhas fotos" apaga tudo. Só as peças do catálogo escolhidas ficam lembradas no navegador.
- Os espaços do Hugging Face guardam as fotos temporariamente para processar o pedido. Na FASHN, o resultado fica disponível por no máximo 60 minutos.
- No plano gratuito do Gemini, o Google pode usar as conversas do chat para melhorar os produtos dele. Oriente quem usar o site a **não colocar dados pessoais no chat**.

---

## Publicar na Vercel (grátis)

1. **GitHub:** crie um repositório e envie **tudo o que está dentro** da pasta `modaclick`. O `index.html`, o `package.json`, o `vercel.json` e a pasta `api` precisam ficar na raiz.
2. **Vercel:** em vercel.com, entre com o GitHub → **Add New → Project** → importe o repositório → **Framework Preset: Other** → **Deploy**.
3. **Chat (grátis):** crie a chave em **aistudio.google.com/apikey**. Na Vercel: projeto → **Settings → Environments → Production** → adicione `GEMINI_API_KEY` → **Save** → **Deployments → ⋯ → Redeploy**.
4. Para atualizar o site, envie os arquivos novos ao GitHub. A Vercel publica sozinha.

**Variáveis (todas opcionais):**

| Nome | Para que serve |
|---|---|
| `HF_TOKEN` | Token "Read" do Hugging Face: aumenta a cota da IA gratuita do provador |
| `GEMINI_API_KEY` | Liga o chat Moda Click IA (grátis) |
| `GEMINI_MODEL` | Troca o modelo do chat (padrão `gemini-3.8-flash`) |
| `FASHN_API_KEY` | Liga a opção paga "IA pelo servidor" no provador |
| `FASHN_MODE` | `performance`, `balanced` (padrão) ou `quality` |
| `ALLOWED_ORIGINS` | Libera outros sites a usar o chat (ex.: `null` para iframe `srcdoc`) |

---

## Fotos do catálogo
**Fotos próprias (recomendado para o provador):** a IA do provador funciona melhor com a **peça sozinha, de frente e em fundo liso** (sem pessoa vestindo).
1. Salvem a foto na pasta `img/` com o nome do ID da peça (ex.: `img/ves-01.jpg`).
2. No `index.html`, na linha da peça, troquem `foto: '…', credito: '…'` por `arquivo: 'img/ves-01.jpg', enquadrar: 'contain'`.
3. Enviem a foto (dentro da pasta `img` no GitHub) e o `index.html`.
Exemplo pronto: as peças `jaq-04` (jaqueta de couro) e `jaq-05` (moletom).

**Fotos do Unsplash:**
- O site tenta, nesta ordem: **Unsplash** → cópia local em `img/<id>.jpg` → **imagem padrão** do ModaClick. Nunca fica um espaço vazio.
- A prévia do Claude bloqueia fotos de outros sites. No navegador ou no site publicado, elas carregam.
- Para não depender do Unsplash: com o Node 18+, rode `node ferramentas/baixar-fotos.mjs` e publique junto com a pasta `img/`.

## Como adicionar peças ao catálogo
No `index.html`, procure `const CATALOGO = [` e copie um bloco:
```js
{ id: 'ves-07', nome: 'Vestido rosa', categoria: 'Vestidos', cores: ['Rosa'], tamanhos: ['P','M','G'], estilo: 'Festa',
  descricao: 'Descrição curta da peça.', foto: '1234567890-abcdef', credito: 'nome-da-foto-ABC123' },
```
Com foto própria, no lugar de `foto` e `credito`: `arquivo: 'img/ves-07.jpg', enquadrar: 'contain'`.
- **Categorias:** Camisetas, Blusas, Jaquetas (parte de cima) · Calças, Saias (parte de baixo) · Vestidos, Conjuntos (peça única) · Acessórios (não entram no provador).
- `foto` é o código da imagem no Unsplash (a parte depois de `photo-`); `credito` é o final do endereço `unsplash.com/photos/...`.
- `enquadrar: 'contain'` mostra a peça inteira, sem cortes. Use em fotos da peça sozinha.
- **Cor nova:** adicione também em `CORES_HEX`. A IA do chat passa a recomendar as peças novas automaticamente.

## Testar no computador sem publicar
- **IA gratuita:** só abrir o `index.html` no Chrome ou Edge, com internet.
- **Chat, FASHN e IA gratuita pelo servidor:** com o Node 18+, copie `.env.example` para `.env`, coloque as chaves, rode `npm install` (uma vez) e `node servidor-local.mjs`, e abra `http://localhost:3000`.
