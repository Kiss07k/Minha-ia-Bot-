[index.html](https://github.com/user-attachments/files/35553678/index.html)
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
<meta name="theme-color" content="#0d1117">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="mobile-web-app-capable" content="yes">
<title>Teste IA K 01</title>
<link rel="manifest" href="manifest.json">
<link rel="icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><rect width='100' height='100' rx='22' fill='%23238636'/><text x='50' y='68' font-size='55' text-anchor='middle' fill='white' font-family='Arial' font-weight='bold'>K</text></svg>">
<style>
:root {
--fundo: #0d1117;
--barra: #161b22;
--borda: #30363d;
--texto: #f0f6fc;
--texto-secundario: #8b949e;
--azul: #238636;
--azul-hover: #2ea043;
--usuario: #1d4ed8;
--ia: #21262d;
--groq: #f55036;
}
* { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
html, body {
margin: 0;
height: 100%;
overflow: hidden;
background: var(--fundo);
color: var(--texto);
font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Arial, sans-serif;
}
body {
display: flex;
flex-direction: column;
padding-top: env(safe-area-inset-top);
padding-bottom: env(safe-area-inset-bottom);
}
.tela-login {
position: fixed;
inset: 0;
background: rgba(13, 17, 23, 0.96);
backdrop-filter: blur(10px);
display: none;
align-items: center;
justify-content: center;
padding: 16px;
z-index: 100;
overflow-y: auto;
}
.login-cartao {
width: 100%;
max-width: 560px;
background: var(--barra);
border: 1px solid var(--borda);
border-radius: 18px;
padding: 20px 18px;
box-shadow: 0 20px 60px rgba(0, 0, 0, 0.75);
margin: auto;
}
.logo {
width: 48px;
height: 48px;
border-radius: 14px;
margin: 0 auto 10px;
display: flex;
align-items: center;
justify-content: center;
background: linear-gradient(135deg, #238636, #1a7f37);
color: white;
font-size: 24px;
font-weight: bold;
}
h1 { margin: 0 0 6px; text-align: center; font-size: 19px; }
.subtitulo {
margin: 0 0 14px;
text-align: center;
color: var(--texto-secundario);
line-height: 1.45;
font-size: 12.5px;
}
label {
display: flex;
justify-content: space-between;
align-items: center;
margin-bottom: 3px;
color: #c9d1d9;
font-weight: 600;
font-size: 12px;
}
label a {
color: #58a6ff;
text-decoration: none;
font-size: 11px;
font-weight: 500;
}
label a:hover { text-decoration: underline; }
input, select, textarea {
width: 100%;
border: 1px solid var(--borda);
border-radius: 8px;
background: #0d1117;
color: var(--texto);
font-family: inherit;
font-size: 14px;
outline: none;
}
input { padding: 10px 12px; margin-bottom: 9px; }
input:focus, select:focus, textarea:focus {
border-color: #58a6ff;
box-shadow: 0 0 0 3px rgba(88, 166, 255, 0.15);
}
.grade-chaves {
display: grid;
grid-template-columns: 1fr 1fr;
gap: 0 10px;
}
.campo-full { grid-column: 1 / -1; }
.linha-cf {
display: grid;
grid-template-columns: 1fr 1fr;
gap: 6px;
}
button {
border: 0;
border-radius: 10px;
padding: 11px 14px;
cursor: pointer;
color: white;
font-family: inherit;
font-size: 14px;
font-weight: 600;
}
.botoes-modal { display: flex; flex-direction: column; gap: 8px; margin-top: 6px; }
.botao-principal { width: 100%; background: var(--azul); font-size: 15px; padding: 13px; }
.botao-principal:hover { background: var(--azul-hover); }
.botao-cancelar { width: 100%; background: #21262d; border: 1px solid var(--borda); color: #c9d1d9; }
.aviso-acesso-livre {
text-align: center;
margin-top: 4px;
color: #8b949e;
font-size: 11.5px;
}
.erro {
min-height: 16px;
margin-top: 6px;
color: #ff7b72;
text-align: center;
font-size: 13px;
}
.app {
flex: 1;
display: flex;
flex-direction: column;
min-height: 0;
}
.topo {
min-height: 58px;
display: flex;
align-items: center;
justify-content: space-between;
gap: 8px;
padding: 6px 12px;
background: rgba(22, 27, 34, 0.97);
border-bottom: 1px solid var(--borda);
position: sticky;
top: 0;
z-index: 10;
}
.marca { display: flex; align-items: center; gap: 10px; min-width: 0; }
.marca-icone {
width: 36px;
height: 36px;
flex-shrink: 0;
display: flex;
align-items: center;
justify-content: center;
background: var(--azul);
border-radius: 10px;
font-weight: bold;
font-size: 16px;
}
.marca-titulo { font-weight: bold; font-size: 15px; }
.marca-subtitulo {
color: var(--texto-secundario);
font-size: 11.5px;
margin-top: 1px;
white-space: nowrap;
overflow: hidden;
text-overflow: ellipsis;
max-width: 140px;
}
.acoes-topo { display: flex; align-items: center; gap: 6px; flex-wrap: wrap; justify-content: flex-end; }
.seletor-modelo {
width: auto;
max-width: 180px;
padding: 7px 8px;
font-size: 12px;
background: #21262d;
border: 1px solid var(--borda);
border-radius: 9px;
cursor: pointer;
}
.botao-groq { background: #21262d; border: 1px solid var(--groq); color: #ffa192; padding: 7px 10px; font-size: 12px; }
.botao-groq.conectado { background: rgba(35, 134, 54, 0.2); border-color: #2ea043; color: #7ee787; }
.botao-novo { background: var(--azul); padding: 7px 10px; font-size: 12px; }
.botao-secundario { background: #21262d; border: 1px solid var(--borda); padding: 7px 9px; font-size: 12px; }
.botao-sair { background: transparent; border: 1px solid #8b2925; color: #ff7b72; padding: 7px 9px; font-size: 12px; }
.chat-area {
flex: 1;
overflow-y: auto;
-webkit-overflow-scrolling: touch;
}
.mensagens { padding: 18px 12px 20px; }
.mensagem { display: flex; gap: 10px; margin: 0 auto 18px; max-width: 820px; }
.avatar {
width: 34px;
height: 34px;
flex-shrink: 0;
border-radius: 10px;
display: flex;
align-items: center;
justify-content: center;
font-size: 14px;
font-weight: bold;
}
.avatar-ia { background: var(--azul); }
.avatar-usuario { background: var(--usuario); }
.conteudo-mensagem { flex: 1; min-width: 0; }
.nome-mensagem { margin-bottom: 5px; font-weight: 600; font-size: 12.5px; color: #c9d1d9; }
.texto-mensagem {
background: var(--ia);
border: 1px solid var(--borda);
padding: 12px 14px;
border-radius: 4px 14px 14px 14px;
line-height: 1.55;
white-space: pre-wrap;
overflow-wrap: break-word;
font-size: 14.5px;
}
.mensagem.usuario { flex-direction: row-reverse; }
.mensagem.usuario .conteudo-mensagem { display: flex; flex-direction: column; align-items: flex-end; }
.mensagem.usuario .texto-mensagem { background: #172554; border-color: #1e40af; border-radius: 14px 4px 14px 14px; }
.mensagem.usuario .nome-mensagem { color: #93c5fd; }
.anexos-mensagem {
display: flex;
flex-wrap: wrap;
gap: 6px;
margin-bottom: 8px;
}
.badge-anexo-msg {
display: inline-flex;
align-items: center;
gap: 5px;
background: rgba(13, 17, 23, 0.7);
border: 1px solid rgba(147, 197, 253, 0.35);
color: #dbeafe;
padding: 4px 9px;
border-radius: 7px;
font-size: 12px;
font-family: monospace;
}
.preview-imagem-msg {
max-width: 220px;
max-height: 150px;
border-radius: 8px;
border: 1px solid rgba(255, 255, 255, 0.2);
display: block;
margin-top: 6px;
}
.bloco-codigo {
margin: 12px 0;
background: #0d1117;
border: 1px solid var(--borda);
border-radius: 10px;
overflow: hidden;
}
.topo-codigo {
display: flex;
align-items: center;
justify-content: space-between;
padding: 6px 12px;
background: #161b22;
border-bottom: 1px solid var(--borda);
font-size: 12px;
color: var(--texto-secundario);
font-family: monospace;
}
.btn-copiar {
background: #21262d;
border: 1px solid var(--borda);
color: #c9d1d9;
padding: 3px 9px;
font-size: 11px;
border-radius: 6px;
}
.bloco-codigo pre {
margin: 0;
padding: 12px;
overflow-x: auto;
font-family: Consolas, Monaco, monospace;
font-size: 13px;
line-height: 1.45;
color: #e6edf3;
}
.codigo-inline {
background: rgba(110, 118, 129, 0.25);
padding: 2px 6px;
border-radius: 5px;
font-family: Consolas, Monaco, monospace;
font-size: 0.9em;
color: #79c0ff;
}
.digitando { color: var(--texto-secundario); font-style: italic; }
.area-envio-fixa {
padding: 10px 12px 14px;
background: linear-gradient(to top, var(--fundo) 75%, rgba(13, 17, 23, 0));
flex-shrink: 0;
}
.caixa-composer {
max-width: 820px;
margin: 0 auto;
background: var(--barra);
border: 1px solid var(--borda);
border-radius: 14px;
padding: 8px 10px;
transition: border-color 0.2s, box-shadow 0.2s;
}
.caixa-composer.arrastando {
border-color: #58a6ff;
box-shadow: 0 0 0 3px rgba(88, 166, 255, 0.25);
background: #1c2430;
}
.lista-anexos-pendentes {
display: none;
flex-wrap: wrap;
gap: 7px;
padding: 4px 4px 8px;
border-bottom: 1px solid var(--borda);
margin-bottom: 6px;
}
.lista-anexos-pendentes.ativo { display: flex; }
.chip-anexo {
display: inline-flex;
align-items: center;
gap: 7px;
background: #21262d;
border: 1px solid var(--borda);
color: #e6edf3;
padding: 5px 9px;
border-radius: 8px;
font-size: 12px;
max-width: 220px;
}
.chip-anexo-nome {
overflow: hidden;
text-overflow: ellipsis;
white-space: nowrap;
}
.chip-anexo-tamanho {
color: var(--texto-secundario);
font-size: 11px;
flex-shrink: 0;
}
.chip-anexo-remover {
background: transparent;
color: #ff7b72;
padding: 0 3px;
font-size: 15px;
line-height: 1;
border-radius: 4px;
}
.formulario-chat {
display: flex;
align-items: flex-end;
gap: 8px;
}
.botao-anexar {
width: 42px;
height: 42px;
flex-shrink: 0;
padding: 0;
background: #21262d;
border: 1px solid var(--borda);
color: #c9d1d9;
font-size: 18px;
display: flex;
align-items: center;
justify-content: center;
}
.botao-anexar:hover {
border-color: #58a6ff;
color: #58a6ff;
}
textarea {
min-height: 42px;
max-height: 140px;
resize: none;
padding: 10px 8px;
border: 0;
background: transparent;
font-size: 15px;
}
.botao-enviar {
width: 42px;
height: 42px;
flex-shrink: 0;
padding: 0;
background: var(--azul);
font-size: 20px;
}
.botao-enviar:disabled { opacity: 0.45; cursor: not-allowed; }
.aviso {
max-width: 820px;
margin: 6px auto 0;
color: var(--texto-secundario);
text-align: center;
font-size: 11.5px;
}
@media (max-width: 640px) {
.grade-chaves, .linha-cf { grid-template-columns: 1fr; }
.seletor-modelo { max-width: 130px; font-size: 11px; }
.marca-subtitulo { max-width: 110px; }
.mensagens { padding: 14px 10px 16px; }
}
</style>
</head>
<body>

<section class="tela-login" id="telaGroq">
<div class="login-cartao">
<div class="logo">K</div>
<h1>Identificação & 11 APIs 100% Grátis</h1>
<p class="subtitulo">
Informe seu nome para iniciar. Use a chave da turma (Groq) ou cole sua API Key gratuita (sem cartão) de qualquer um dos 11 provedores abaixo:
</p>
<form id="formGroq">
<label for="nomeAluno">Seu nome</label>
<input id="nomeAluno" type="text" placeholder="Exemplo: João da Silva" maxlength="60" autocomplete="name" required>

<div class="grade-chaves">
<div>
<label for="chaveGroqAluno">
<span>1. Groq (Grátis • 1k/dia)</span>
<a href="https://console.groq.com/keys" target="_blank" rel="noopener">Gerar ↗</a>
</label>
<input id="chaveGroqAluno" type="password" placeholder="gsk_... (opcional)" autocomplete="off">
</div>
<div>
<label for="chaveGeminiAluno">
<span>2. Google Gemini (Grátis)</span>
<a href="https://aistudio.google.com/apikey" target="_blank" rel="noopener">Gerar ↗</a>
</label>
<input id="chaveGeminiAluno" type="password" placeholder="AIza... (opcional)" autocomplete="off">
</div>
<div>
<label for="chaveOpenRouterAluno">
<span>3. OpenRouter (:free)</span>
<a href="https://openrouter.ai/keys" target="_blank" rel="noopener">Gerar ↗</a>
</label>
<input id="chaveOpenRouterAluno" type="password" placeholder="sk-or-v1-... (opcional)" autocomplete="off">
</div>
<div>
<label for="chaveMistralAluno">
<span>4. Mistral AI (1B tok/mês)</span>
<a href="https://console.mistral.ai/api-keys" target="_blank" rel="noopener">Gerar ↗</a>
</label>
<input id="chaveMistralAluno" type="password" placeholder="Chave Mistral (opcional)" autocomplete="off">
</div>
<div>
<label for="chaveCerebrasAluno">
<span>5. Cerebras (1M tok/dia)</span>
<a href="https://cloud.cerebras.ai" target="_blank" rel="noopener">Gerar ↗</a>
</label>
<input id="chaveCerebrasAluno" type="password" placeholder="csk-... (opcional)" autocomplete="off">
</div>
<div>
<label for="chaveNvidiaAluno">
<span>6. NVIDIA NIM (Grátis)</span>
<a href="https://build.nvidia.com" target="_blank" rel="noopener">Gerar ↗</a>
</label>
<input id="chaveNvidiaAluno" type="password" placeholder="nvapi-... (opcional)" autocomplete="off">
</div>
<div>
<label for="chaveGithubAluno">
<span>7. GitHub Models (Grátis)</span>
<a href="https://github.com/settings/tokens" target="_blank" rel="noopener">Gerar PAT ↗</a>
</label>
<input id="chaveGithubAluno" type="password" placeholder="ghp_... ou github_pat_..." autocomplete="off">
</div>
<div>
<label for="chaveAxForgeAluno">
<span>8. AxForge (3M tok/mês)</span>
<a href="https://axforge.dev" target="_blank" rel="noopener">Gerar ↗</a>
</label>
<input id="chaveAxForgeAluno" type="password" placeholder="Chave AxForge (opcional)" autocomplete="off">
</div>
<div>
<label for="chaveZaiAluno">
<span>9. Z.ai GLM-4.7-Flash</span>
<a href="https://z.ai" target="_blank" rel="noopener">Gerar ↗</a>
</label>
<input id="chaveZaiAluno" type="password" placeholder="Chave Z.ai (opcional)" autocomplete="off">
</div>
<div>
<label for="chaveCohereAluno">
<span>10. Cohere (1.000/mês)</span>
<a href="https://dashboard.cohere.com/api-keys" target="_blank" rel="noopener">Gerar ↗</a>
</label>
<input id="chaveCohereAluno" type="password" placeholder="Chave Cohere (opcional)" autocomplete="off">
</div>
<div class="campo-full">
<label for="chaveCfTokenAluno">
<span>11. Cloudflare Workers AI (10.000 Neurons/dia)</span>
<a href="https://dash.cloudflare.com/profile/api-tokens" target="_blank" rel="noopener">Gerar Token ↗</a>
</label>
<div class="linha-cf">
<input id="chaveCfTokenAluno" type="password" placeholder="API Token Cloudflare" autocomplete="off">
<input id="chaveCfAccountAluno" type="text" placeholder="Account ID Cloudflare" autocomplete="off">
</div>
</div>
</div>

<div class="botoes-modal">
<button class="botao-principal" type="submit">Entrar no chat</button>
<button class="botao-cancelar" id="botaoCancelarGroq" type="button">Entrar sem nome (Acesso Livre)</button>
<div class="aviso-acesso-livre">Acesso concedido por 15 minutos • Fallback automático ativo</div>
</div>
<div class="erro" id="erroGroq"></div>
</form>
</div>
</section>

<main class="app" id="app">
<header class="topo">
<div class="marca">
<div class="marca-icone">K</div>
<div class="marca-texto">
<div class="marca-titulo">Teste IA K 01</div>
<div class="marca-subtitulo" id="textoStatusTopo">Acesso Livre • Chave da Turma</div>
</div>
</div>
<div class="acoes-topo">
<select class="seletor-modelo" id="seletorModelo" title="Alterar modelo 100% gratuito">
<optgroup label="Groq (Grátis • Ultra Rápido)">
<option value="groq:openai/gpt-oss-20b" selected>Groq • openai/gpt-oss-20b</option>
<option value="groq:openai/gpt-oss-120b">Groq • openai/gpt-oss-120b</option>
<option value="groq:qwen/qwen3.8-27b">Groq • qwen/qwen3.8-27b</option>
<option value="groq:llama-3.3-70b-versatile">Groq • llama-3.3-70b</option>
<option value="groq:meta-llama/llama-4-scout-17b-16e-instruct">Groq • Llama 4 Scout</option>
</optgroup>
<optgroup label="Google Gemini (Grátis)">
<option value="gemini:gemini-3.8-flash">Gemini • gemini-3.8-flash</option>
<option value="gemini:gemini-3.6-flash">Gemini • gemini-3.6-flash</option>
<option value="gemini:gemini-2.5-flash">Gemini • gemini-2.5-flash</option>
<option value="gemini:gemma-4-31b-it">Gemini • gemma-4-31b-it</option>
</optgroup>
<optgroup label="OpenRouter (:free)">
<option value="openrouter:openrouter/free">OpenRouter • Auto-Router</option>
<option value="openrouter:nvidia/nemotron-3-super-120b-a12b:free">OpenRouter • Nemotron 3</option>
<option value="openrouter:google/gemma-4-31b-it:free">OpenRouter • Gemma 4</option>
<option value="openrouter:qwen/qwen3-coder:free">OpenRouter • Qwen 3 Coder</option>
</optgroup>
<optgroup label="Mistral AI">
<option value="mistral:codestral-latest">Mistral • codestral</option>
<option value="mistral:mistral-large-latest">Mistral • large</option>
<option value="mistral:mistral-small-latest">Mistral • small</option>
</optgroup>
<optgroup label="Cerebras">
<option value="cerebras:gpt-oss-120b">Cerebras • gpt-oss-120b</option>
<option value="cerebras:llama-3.3-70b">Cerebras • llama-3.3-70b</option>
<option value="cerebras:qwen-3-32b">Cerebras • qwen-3-32b</option>
</optgroup>
<optgroup label="NVIDIA NIM">
<option value="nvidia:deepseek-ai/deepseek-r1">NVIDIA • DeepSeek-R1</option>
<option value="nvidia:qwen/qwen2.5-coder-32b-instruct">NVIDIA • Qwen 2.5 Coder</option>
<option value="nvidia:nvidia/llama-3.1-70b-instruct">NVIDIA • Llama 3.1 70B</option>
</optgroup>
<optgroup label="GitHub Models">
<option value="github:gpt-4.1">GitHub • GPT-4.1</option>
<option value="github:gpt-4o">GitHub • GPT-4o</option>
<option value="github:DeepSeek-R1">GitHub • DeepSeek-R1</option>
</optgroup>
<optgroup label="AxForge">
<option value="axforge:qwen3.8-27b">AxForge • qwen3.8-27b</option>
<option value="axforge:glm-5.3-flash">AxForge • glm-5.3-flash</option>
<option value="axforge:mimo-v2.6-flash">AxForge • mimo-v2.6-flash</option>
</optgroup>
<optgroup label="Cloudflare Workers AI">
<option value="cloudflare:@cf/openai/gpt-oss-120b">Cloudflare • gpt-oss-120b</option>
<option value="cloudflare:@cf/meta/llama-3.3-70b-instruct-fp8-fast">Cloudflare • Llama 3.3</option>
</optgroup>
<optgroup label="Z.ai">
<option value="zai:glm-4.7-flash">Z.ai • GLM-4.7-Flash</option>
</optgroup>
<optgroup label="Cohere">
<option value="cohere:command-a-03-2025">Cohere • command-a</option>
<option value="cohere:command-r-plus-08-2024">Cohere • command-r-plus</option>
</optgroup>
</select>
<button class="botao-novo" id="botaoNovoChat" type="button">+ Novo</button>
<button class="botao-groq" id="botaoAbrirGroq" type="button">Chaves</button>
<button class="botao-secundario" id="botaoExportar" type="button">TXT</button>
<button class="botao-sair" id="botaoSair" type="button">Sair</button>
</div>
</header>

<section class="chat-area">
<div class="mensagens" id="mensagens"></div>
</section>

<div class="area-envio-fixa">
<div class="caixa-composer" id="caixaComposer">
<div class="lista-anexos-pendentes" id="listaAnexosPendentes"></div>
<form class="formulario-chat" id="formChat">
<input type="file" id="inputArquivo" multiple hidden accept=".txt,.log,.md,.csv,.json,.xml,.yaml,.yml,.py,.sh,.bash,.js,.ts,.php,.html,.css,.sql,.c,.cpp,.java,.go,.rs,.rb,.ps1,.bat,.conf,.ini,.cfg,.env,.nmap,.gnmap,.png,.jpg,.jpeg,.webp,.pdf">
<button class="botao-anexar" id="botaoAnexar" type="button" title="Anexar arquivos">📎</button>
<textarea id="campoMensagem" placeholder="Digite ou anexe logs, código, Nmap, imagens..." maxlength="4000" rows="1" autocomplete="off"></textarea>
<button class="botao-enviar" id="botaoEnviar" type="submit">↑</button>
</form>
</div>
<div class="aviso" id="statusModelo">Pronto • Modelo: openai/gpt-oss-20b</div>
</div>
</main>

<script>
const _kParts = ["Z3NrX2Z3cndV", "UkM1VWNjVVRsRmVYMFJS", "V0dkeWIzRllJa291U2Fo", "Z1lsT2sxU0NLbVdobzRrRnE="];
const _gemParts = [];
const _orParts = [];
const _mistralParts = [];
const _cerebrasParts = [];
const _nvidiaParts = [];
const _ghParts = [];
const _axforgeParts = [];
const _zaiParts = [];
const _coParts = [];
const _cfTokenParts = [];
const _cfAccountParts = [];

function decodificarBase64(partes) {
try { return partes.length ? atob(partes.join("")) : ""; } catch (e) { return ""; }
}

const ENDPOINTS = {
groq: "https://api.groq.com/openai/v1/chat/completions",
openrouter: "https://openrouter.ai/api/v1/chat/completions",
mistral: "https://api.mistral.ai/v1/chat/completions",
cerebras: "https://api.cerebras.ai/v1/chat/completions",
nvidia: "https://integrate.api.nvidia.com/v1/chat/completions",
github: "https://models.github.ai/inference/chat/completions",
axforge: "https://api.axforge.dev/v1/chat/completions",
zai: "https://api.z.ai/api/paas/v4/chat/completions",
cohere: "https://api.cohere.com/v2/chat"
};

const GROQ_MODELS_ENDPOINT = "https://api.groq.com/openai/v1/models";

const STORAGE_KEYS = {
groq: "teste_ia_k_01_groq_key_aluno",
gemini: "teste_ia_k_01_gemini_key_aluno",
openrouter: "teste_ia_k_01_openrouter_key_aluno",
mistral: "teste_ia_k_01_mistral_key_aluno",
cerebras: "teste_ia_k_01_cerebras_key_aluno",
nvidia: "teste_ia_k_01_nvidia_key_aluno",
github: "teste_ia_k_01_github_key_aluno",
axforge: "teste_ia_k_01_axforge_key_aluno",
zai: "teste_ia_k_01_zai_key_aluno",
cohere: "teste_ia_k_01_cohere_key_aluno",
cfToken: "teste_ia_k_01_cf_token_aluno",
cfAccount: "teste_ia_k_01_cf_account_aluno"
};

const STORAGE_MODELO = "teste_ia_k_01_modelo_selecionado";
const STORAGE_NOME_ALUNO = "teste_ia_k_01_nome_aluno";
const STORAGE_CHAT = "teste_ia_k_01_historico_chat";
const STORAGE_ACESSO_LIVRE = "teste_ia_k_01_acesso_livre_expira";
const TEMPO_ACESSO_LIVRE = 15 * 60 * 1000;

const telaGroq = document.getElementById("telaGroq");
const formGroq = document.getElementById("formGroq");
const nomeAlunoInput = document.getElementById("nomeAluno");
const inputsChave = {
groq: document.getElementById("chaveGroqAluno"),
gemini: document.getElementById("chaveGeminiAluno"),
openrouter: document.getElementById("chaveOpenRouterAluno"),
mistral: document.getElementById("chaveMistralAluno"),
cerebras: document.getElementById("chaveCerebrasAluno"),
nvidia: document.getElementById("chaveNvidiaAluno"),
github: document.getElementById("chaveGithubAluno"),
axforge: document.getElementById("chaveAxForgeAluno"),
zai: document.getElementById("chaveZaiAluno"),
cohere: document.getElementById("chaveCohereAluno"),
cfToken: document.getElementById("chaveCfTokenAluno"),
cfAccount: document.getElementById("chaveCfAccountAluno")
};

const erroGroq = document.getElementById("erroGroq");
const botaoCancelarGroq = document.getElementById("botaoCancelarGroq");
const seletorModelo = document.getElementById("seletorModelo");
const textoStatusTopo = document.getElementById("textoStatusTopo");
const statusModelo = document.getElementById("statusModelo");
const botaoNovoChat = document.getElementById("botaoNovoChat");
const botaoAbrirGroq = document.getElementById("botaoAbrirGroq");
const botaoSair = document.getElementById("botaoSair");
const mensagens = document.getElementById("mensagens");
const caixaComposer = document.getElementById("caixaComposer");
const listaAnexosPendentes = document.getElementById("listaAnexosPendentes");
const inputArquivo = document.getElementById("inputArquivo");
const botaoAnexar = document.getElementById("botaoAnexar");
const formChat = document.getElementById("formChat");
const campoMensagem = document.getElementById("campoMensagem");
const botaoEnviar = document.getElementById("botaoEnviar");
const botaoExportar = document.getElementById("botaoExportar");

let chavesPessoais = { groq:"", gemini:"", openrouter:"", mistral:"", cerebras:"", nvidia:"", github:"", axforge:"", zai:"", cohere:"", cfToken:"", cfAccount:"" };
let modeloSelecionado = "groq:openai/gpt-oss-20b";
let nomeUsuario = "Você";
let conversas = [];
let anexosPendentes = [];
let respondendo = false;

const NOMES_PROVEDOR = {
groq: "Groq", gemini: "Google Gemini", openrouter: "OpenRouter", mistral: "Mistral AI",
cerebras: "Cerebras", nvidia: "NVIDIA NIM", github: "GitHub Models", axforge: "AxForge",
zai: "Z.ai (GLM)", cohere: "Cohere", cloudflare: "Cloudflare AI"
};

const LINKS_GERACAO = {
groq: "console.groq.com/keys", gemini: "aistudio.google.com/apikey", openrouter: "openrouter.ai/keys",
mistral: "console.mistral.ai/api-keys", cerebras: "cloud.cerebras.ai", nvidia: "build.nvidia.com",
github: "github.com/settings/tokens", axforge: "axforge.dev", zai: "z.ai",
cohere: "dashboard.cohere.com/api-keys", cloudflare: "dash.cloudflare.com/profile/api-tokens"
};

const MODELO_PADRAO_POR_PROVEDOR = {
groq: "groq:openai/gpt-oss-20b", gemini: "gemini:gemini-3.8-flash", openrouter: "openrouter:openrouter/free",
mistral: "mistral:codestral-latest", cerebras: "cerebras:gpt-oss-120b", nvidia: "nvidia:deepseek-ai/deepseek-r1",
github: "github:gpt-4.1", axforge: "axforge:qwen3.8-27b", cloudflare: "cloudflare:@cf/openai/gpt-oss-120b",
zai: "zai:glm-4.7-flash", cohere: "cohere:command-a-03-2025"
};

function parseModelo(valor) {
const idx = valor.indexOf(":");
if (idx === -1) return { provedor: "groq", modelo: valor };
return { provedor: valor.slice(0, idx), modelo: valor.slice(idx + 1) };
}

function obterChaveAtiva(chaveNome) {
if (chavesPessoais[chaveNome]) return chavesPessoais[chaveNome];
const mapaPadrao = {
groq: _kParts, gemini: _gemParts, openrouter: _orParts, mistral: _mistralParts,
cerebras: _cerebrasParts, nvidia: _nvidiaParts, github: _ghParts, axforge: _axforgeParts,
zai: _zaiParts, cohere: _coParts, cfToken: _cfTokenParts, cfAccount: _cfAccountParts
};
return decodificarBase64(mapaPadrao[chaveNome] || []);
}

function provedoresComChavePessoal() {
const lista = [];
Object.keys(MODELO_PADRAO_POR_PROVEDOR).forEach(p => {
if (p === "cloudflare") {
if (chavesPessoais.cfToken && chavesPessoais.cfAccount) lista.push("cloudflare");
} else if (chavesPessoais[p]) lista.push(p);
});
return lista;
}

function provedorDisponivel(provedor) {
if (provedor === "cloudflare") return Boolean(obterChaveAtiva("cfToken") && obterChaveAtiva("cfAccount"));
return Boolean(obterChaveAtiva(provedor));
}

function acessoLivreValido() {
const expiracao = Number(localStorage.getItem(STORAGE_ACESSO_LIVRE) || 0);
return expiracao > Date.now();
}

function verificarAcessoLivre() {
if (nomeUsuario === "Você" && provedoresComChavePessoal().length === 0 && !acessoLivreValido()) {
localStorage.removeItem(STORAGE_ACESSO_LIVRE);
telaGroq.style.display = "flex";
nomeAlunoInput.focus();
return false;
}
return true;
}

function atualizarInterfaceConta() {
const { provedor, modelo } = parseModelo(modeloSelecionado);
const conectados = provedoresComChavePessoal();
if (conectados.length > 0) {
const nomes = conectados.map(p => NOMES_PROVEDOR[p]);
textoStatusTopo.textContent = `${nomeUsuario} • ${nomes.join(", ")}`;
botaoAbrirGroq.textContent = `Chaves (${conectados.length})`;
botaoAbrirGroq.classList.add("conectado");
} else if (nomeUsuario !== "Você") {
textoStatusTopo.textContent = `Aluno(a): ${nomeUsuario} • Chave da Turma`;
botaoAbrirGroq.textContent = "Chaves";
botaoAbrirGroq.classList.remove("conectado");
} else {
textoStatusTopo.textContent = "Acesso Livre • Chave da Turma";
botaoAbrirGroq.textContent = "Chaves";
botaoAbrirGroq.classList.remove("conectado");
}
statusModelo.textContent = `Provedor: ${NOMES_PROVEDOR[provedor] || provedor} • Modelo: ${modelo}`;
}

function carregarHistorico() {
try { return JSON.parse(localStorage.getItem(STORAGE_CHAT)) || []; } catch (e) { return []; }
}

function salvarHistorico() {
localStorage.setItem(STORAGE_CHAT, JSON.stringify(conversas));
}

function formatarTamanhoArquivo(bytes) {
if (bytes < 1024) return bytes + " B";
if (bytes < 1024 * 1024) return (bytes / 1024).toFixed(1) + " KB";
return (bytes / (1024 * 1024)).toFixed(2) + " MB";
}

function renderizarAnexosPendentes() {
listaAnexosPendentes.innerHTML = "";
if (anexosPendentes.length === 0) {
listaAnexosPendentes.classList.remove("ativo");
return;
}
listaAnexosPendentes.classList.add("ativo");
anexosPendentes.forEach((anexo, index) => {
const chip = document.createElement("div");
chip.className = "chip-anexo";
const icone = anexo.categoria === "imagem" ? "🖼️" : (anexo.categoria === "pdf" ? "📕" : "📄");
chip.innerHTML = `
<span>${icone}</span>
<span class="chip-anexo-nome" title="${escaparHTML(anexo.nome)}">${escaparHTML(anexo.nome)}</span>
<span class="chip-anexo-tamanho">${formatarTamanhoArquivo(anexo.tamanho)}</span>
<button type="button" class="chip-anexo-remover" data-index="${index}" title="Remover">×</button>
`;
listaAnexosPendentes.appendChild(chip);
});
}

listaAnexosPendentes.addEventListener("click", function (evento) {
const btn = evento.target.closest(".chip-anexo-remover");
if (!btn) return;
const idx = Number(btn.dataset.index);
anexosPendentes.splice(idx, 1);
renderizarAnexosPendentes();
});

function lerArquivo(arquivo) {
return new Promise((resolve, reject) => {
const leitor = new FileReader();
const tipoMime = arquivo.type || "";
const nomeLower = arquivo.name.toLowerCase();
if (tipoMime.startsWith("image/") || /\.(png|jpe?g|webp|gif)$/.test(nomeLower)) {
if (arquivo.size > 4 * 1024 * 1024) { reject(new Error(`A imagem "${arquivo.name}" excede 4 MB.`)); return; }
leitor.onload = () => {
const dataUrl = leitor.result;
const base64 = dataUrl.split(",")[1];
resolve({ nome: arquivo.name, tamanho: arquivo.size, mimeType: tipoMime || "image/png", categoria: "imagem", base64, dataUrl });
};
leitor.onerror = () => reject(new Error(`Falha ao ler ${arquivo.name}`));
leitor.readAsDataURL(arquivo);
return;
}
if (tipoMime === "application/pdf" || nomeLower.endsWith(".pdf")) {
if (arquivo.size > 6 * 1024 * 1024) { reject(new Error(`O PDF "${arquivo.name}" excede 6 MB.`)); return; }
leitor.onload = () => {
const dataUrl = leitor.result;
const base64 = dataUrl.split(",")[1];
resolve({ nome: arquivo.name, tamanho: arquivo.size, mimeType: "application/pdf", categoria: "pdf", base64 });
};
leitor.onerror = () => reject(new Error(`Falha ao ler ${arquivo.name}`));
leitor.readAsDataURL(arquivo);
return;
}
if (arquivo.size > 1.5 * 1024 * 1024) { reject(new Error(`O arquivo de texto "${arquivo.name}" excede 1.5 MB.`)); return; }
leitor.onload = () => {
let conteudoTexto = String(leitor.result || "");
const LIMITE = 28000;
let truncado = false;
if (conteudoTexto.length > LIMITE) { conteudoTexto = conteudoTexto.slice(0, LIMITE); truncado = true; }
resolve({ nome: arquivo.name, tamanho: arquivo.size, mimeType: tipoMime || "text/plain", categoria: "texto", conteudo: conteudoTexto, truncado });
};
leitor.onerror = () => reject(new Error(`Falha ao ler ${arquivo.name}`));
leitor.readAsText(arquivo, "UTF-8");
});
}

async function processarListaArquivos(fileList) {
const arquivos = Array.from(fileList || []);
if (arquivos.length === 0) return;
for (const arq of arquivos) {
if (anexosPendentes.length >= 4) { alert("Máximo de 4 arquivos por mensagem."); break; }
try {
const processado = await lerArquivo(arq);
anexosPendentes.push(processado);
} catch (err) { alert(err.message); }
}
renderizarAnexosPendentes();
campoMensagem.focus();
}

botaoAnexar.addEventListener("click", () => inputArquivo.click());
inputArquivo.addEventListener("change", async function () {
await processarListaArquivos(inputArquivo.files);
inputArquivo.value = "";
});

caixaComposer.addEventListener("dragover", function (e) { e.preventDefault(); caixaComposer.classList.add("arrastando"); });
caixaComposer.addEventListener("dragleave", function () { caixaComposer.classList.remove("arrastando"); });
caixaComposer.addEventListener("drop", async function (e) {
e.preventDefault();
caixaComposer.classList.remove("arrastando");
if (e.dataTransfer?.files?.length) await processarListaArquivos(e.dataTransfer.files);
});

function escaparHTML(texto) {
const el = document.createElement("div");
el.textContent = texto;
return el.innerHTML;
}

function formatarMensagemIA(textoBruto) {
const partes = textoBruto.split(/(```[\s\S]*?```)/g);
let htmlFinal = "";
partes.forEach(parte => {
if (parte.startsWith("```") && parte.endsWith("```")) {
const conteudo = parte.slice(3, -3);
const quebra = conteudo.indexOf("\n");
let linguagem = "código";
let codigo = conteudo;
if (quebra !== -1) {
const primeira = conteudo.slice(0, quebra).trim();
if (primeira && primeira.length < 20 && !primeira.includes(" ")) {
linguagem = primeira;
codigo = conteudo.slice(quebra + 1);
}
}
htmlFinal += `<div class="bloco-codigo"><div class="topo-codigo"><span>${escaparHTML(linguagem)}</span><button type="button" class="btn-copiar" onclick="copiarCodigo(this)">Copiar</button></div><pre><code>${escaparHTML(codigo.replace(/\n$/, ""))}</code></pre></div>`;
} else {
let t = escaparHTML(parte);
t = t.replace(/\*\*(.*?)\*\*/g, "<strong>$1</strong>");
t = t.replace(/`([^`\n]+)`/g, '<code class="codigo-inline">$1</code>');
htmlFinal += t;
}
});
return htmlFinal;
}

window.copiarCodigo = function (botao) {
const pre = botao.closest(".bloco-codigo").querySelector("pre");
navigator.clipboard.writeText(pre.innerText).then(() => {
const original = botao.textContent;
botao.textContent = "Copiado!";
setTimeout(() => { botao.textContent = original; }, 1600);
});
};

function adicionarMensagem(tipo, texto, salvar = true, anexosResumo = [], payloadCompletoIA = null) {
const bloco = document.createElement("article");
bloco.className = "mensagem " + (tipo === "usuario" ? "usuario" : "ia");
const avatar = document.createElement("div");
avatar.className = "avatar " + (tipo === "usuario" ? "avatar-usuario" : "avatar-ia");
avatar.textContent = tipo === "usuario" ? nomeUsuario.charAt(0).toUpperCase() : "K";
const conteudo = document.createElement("div");
conteudo.className = "conteudo-mensagem";
const nome = document.createElement("div");
nome.className = "nome-mensagem";
nome.textContent = tipo === "usuario" ? nomeUsuario : "Teste IA K 01";
const textoMensagem = document.createElement("div");
textoMensagem.className = "texto-mensagem";
if (anexosResumo && anexosResumo.length > 0) {
const galeria = document.createElement("div");
galeria.className = "anexos-mensagem";
anexosResumo.forEach(a => {
const icone = a.categoria === "imagem" ? "🖼️" : (a.categoria === "pdf" ? "📕" : "📄");
const badge = document.createElement("span");
badge.className = "badge-anexo-msg";
badge.textContent = `${icone} ${a.nome} (${formatarTamanhoArquivo(a.tamanho)})`;
galeria.appendChild(badge);
});
textoMensagem.appendChild(galeria);
anexosResumo.forEach(a => {
if (a.categoria === "imagem" && a.dataUrl) {
const img = document.createElement("img");
img.src = a.dataUrl;
img.alt = a.nome;
img.className = "preview-imagem-msg";
textoMensagem.appendChild(img);
}
});
}
const corpo = document.createElement("div");
if (tipo === "ia") corpo.innerHTML = formatarMensagemIA(texto);
else corpo.innerHTML = escaparHTML(texto);
textoMensagem.appendChild(corpo);
conteudo.appendChild(nome);
conteudo.appendChild(textoMensagem);
bloco.appendChild(avatar);
bloco.appendChild(conteudo);
mensagens.appendChild(bloco);
if (salvar) {
const metadados = (anexosResumo || []).map(a => ({ nome: a.nome, tamanho: a.tamanho, categoria: a.categoria }));
conversas.push({ tipo, texto, conteudoIA: payloadCompletoIA || texto, anexos: metadados, data: new Date().toISOString() });
salvarHistorico();
}
rolarParaFinal();
}

function rolarParaFinal() {
const area = document.querySelector(".chat-area");
if (area) area.scrollTop = area.scrollHeight;
}

function mostrarDigitando() {
const bloco = document.createElement("article");
bloco.className = "mensagem ia";
bloco.id = "mensagemDigitando";
bloco.innerHTML = `<div class="avatar avatar-ia">K</div><div class="conteudo-mensagem"><div class="nome-mensagem">Teste IA K 01</div><div class="texto-mensagem digitando">Analisando conteúdo e arquivos...</div></div>`;
mensagens.appendChild(bloco);
rolarParaFinal();
}

function removerDigitando() {
const el = document.getElementById("mensagemDigitando");
if (el) el.remove();
}

function montarSystemPrompt() {
const info = nomeUsuario !== "Você" ? `O nome do aluno é ${nomeUsuario}.` : "";
return `Você é o Teste IA K 01, um assistente técnico especializado em cibersegurança, pentest ético em ambientes autorizados e laboratórios (Kali Linux, Nmap, Gobuster, Nikto, sqlmap, análise de vulnerabilidades, análise de código-fonte, logs de sistema, redes, hardening e Wazuh SIEM), criado pelo instrutor Carlos. ${info} Quando o aluno enviar arquivos (logs, código, saídas de scanner, prints ou PDFs), faça uma análise técnica detalhada apontando falhas, riscos, evidências relevantes e recomendações práticas de correção. Responda sempre em português do Brasil, de forma objetiva e didática, usando blocos de código Markdown.`;
}

function montarTextoComArquivosTexto(textoUsuario, anexos) {
const textos = anexos.filter(a => a.categoria === "texto");
if (textos.length === 0) return textoUsuario;
const blocos = textos.map(a => {
const aviso = a.truncado ? "\n[... conteúdo truncado nos primeiros 28.000 caracteres ...]" : "";
return `\n\n--- INÍCIO DO ARQUIVO: ${a.nome} (${formatarTamanhoArquivo(a.tamanho)}) ---\n\`\`\`\n${a.conteudo}${aviso}\n\`\`\`\n--- FIM DO ARQUIVO: ${a.nome} ---`;
});
return `${textoUsuario}${blocos.join("")}`;
}

async function descobrirModeloGroqDisponivel(apiKey) {
try {
const res = await fetch(GROQ_MODELS_ENDPOINT, { headers: { "Authorization": `Bearer ${apiKey}` } });
if (!res.ok) return null;
const json = await res.json();
const modelos = (json.data || []).map(m => m.id).filter(id => !id.includes("whisper") && !id.includes("guard") && !id.includes("tts") && !id.includes("playai"));
return modelos[0] || null;
} catch (e) { return null; }
}

async function executarProvedor(provedor, modeloInicial, anexosAtuais) {
if (provedor === "cohere") return await consultarCohere(modeloInicial, anexosAtuais);
if (provedor === "gemini") return await consultarGemini(modeloInicial, anexosAtuais);
if (provedor === "cloudflare") return await consultarCloudflare(modeloInicial, anexosAtuais);
return await consultarCompativelOpenAI(provedor, modeloInicial, anexosAtuais);
}

async function consultarCompativelOpenAI(provedor, modeloInicial, anexosAtuais) {
const apiKeyAtiva = obterChaveAtiva(provedor);
if (!apiKeyAtiva) {
return { ok: false, status: 0, texto: `⚠️ Nenhuma API Key gratuita configurada para ${NOMES_PROVEDOR[provedor]}. Clique em "Chaves" e cole sua chave obtida em ${LINKS_GERACAO[provedor]}.` };
}
const temPdf = anexosAtuais.some(a => a.categoria === "pdf");
if (temPdf) {
return { ok: false, status: 400, texto: `⚠️ Arquivos **PDF** são lidos nativamente pelo **Google Gemini**. Selecione um modelo Gemini no topo.` };
}
const messages = [{ role: "system", content: montarSystemPrompt() }];
const historico = conversas.slice(-14);
for (let i = 0; i < historico.length; i++) {
const msg = historico[i];
const ehUltima = (i === historico.length - 1 && msg.tipo === "usuario");
const imagens = ehUltima ? anexosAtuais.filter(a => a.categoria === "imagem") : [];
if (imagens.length > 0) {
const partes = [{ type: "text", text: msg.conteudoIA || msg.texto }];
imagens.forEach(img => partes.push({ type: "image_url", image_url: { url: img.dataUrl } }));
messages.push({ role: "user", content: partes });
} else {
messages.push({ role: msg.tipo === "usuario" ? "user" : "assistant", content: msg.conteudoIA || msg.texto });
}
}
let modeloUsado = modeloInicial;
const headers = { "Content-Type": "application/json", "Authorization": `Bearer ${apiKeyAtiva}` };
if (provedor === "openrouter") {
headers["HTTP-Referer"] = window.location.origin || "https://teste-ia-k.app";
headers["X-Title"] = "Teste IA K 01";
}
const chamarApi = (modelo) => fetch(ENDPOINTS[provedor], {
method: "POST", headers,
body: JSON.stringify({ model: modelo, messages, temperature: 0.6, max_tokens: 2048 })
});
try {
let resposta = await chamarApi(modeloUsado);
let dados = await resposta.json();
if (provedor === "groq" && resposta.status === 404) {
const alt = await descobrirModeloGroqDisponivel(apiKeyAtiva);
if (alt && alt !== modeloUsado) {
modeloUsado = alt;
modeloSelecionado = `groq:${modeloUsado}`;
seletorModelo.value = modeloSelecionado;
localStorage.setItem(STORAGE_MODELO, modeloSelecionado);
resposta = await chamarApi(modeloUsado);
dados = await resposta.json();
}
}
if (!resposta.ok) {
const msgErro = dados.error?.message || dados.message || "Erro desconhecido.";
if (resposta.status === 401) return { ok: false, status: 401, texto: `Erro de autenticação (401) em ${NOMES_PROVEDOR[provedor]}. Verifique a chave.` };
return { ok: false, status: resposta.status, texto: `Erro na API ${NOMES_PROVEDOR[provedor]} (${resposta.status}): ${msgErro}` };
}
atualizarInterfaceConta();
return { ok: true, status: 200, texto: dados.choices?.[0]?.message?.content || "Não consegui gerar uma resposta." };
} catch (erro) {
return { ok: false, status: 0, texto: `Erro de conexão com a API ${NOMES_PROVEDOR[provedor]}. Verifique internet ou chave.` };
}
}

async function consultarCloudflare(modeloInicial, anexosAtuais) {
const token = obterChaveAtiva("cfToken");
const accountId = obterChaveAtiva("cfAccount");
if (!token || !accountId) {
return { ok: false, status: 0, texto: `⚠️ Preencha API Token e Account ID do Cloudflare em "Chaves".` };
}
const messages = [{ role: "system", content: montarSystemPrompt() }];
conversas.slice(-14).forEach(msg => messages.push({ role: msg.tipo === "usuario" ? "user" : "assistant", content: msg.conteudoIA || msg.texto }));
try {
const endpoint = `https://api.cloudflare.com/client/v4/accounts/${encodeURIComponent(accountId)}/ai/v1/chat/completions`;
const resposta = await fetch(endpoint, {
method: "POST",
headers: { "Content-Type": "application/json", "Authorization": `Bearer ${token}` },
body: JSON.stringify({ model: modeloInicial, messages, temperature: 0.6, max_tokens: 2048 })
});
const dados = await resposta.json();
if (!resposta.ok) {
const msgErro = dados.errors?.[0]?.message || dados.error?.message || "Erro desconhecido.";
return { ok: false, status: resposta.status, texto: `Erro Cloudflare AI (${resposta.status}): ${msgErro}` };
}
atualizarInterfaceConta();
return { ok: true, status: 200, texto: dados.choices?.[0]?.message?.content || dados.result?.response || "Sem resposta." };
} catch (e) {
return { ok: false, status: 0, texto: "Erro de conexão com Cloudflare Workers AI." };
}
}

async function consultarCohere(modeloInicial, anexosAtuais) {
const apiKeyAtiva = obterChaveAtiva("cohere");
if (!apiKeyAtiva) return { ok: false, status: 0, texto: `⚠️ Cole sua chave Cohere em "Chaves".` };
const messages = [{ role: "system", content: montarSystemPrompt() }];
conversas.slice(-14).forEach(msg => messages.push({ role: msg.tipo === "usuario" ? "user" : "assistant", content: msg.conteudoIA || msg.texto }));
try {
const resposta = await fetch(ENDPOINTS.cohere, {
method: "POST",
headers: { "Content-Type": "application/json", "Authorization": `Bearer ${apiKeyAtiva}` },
body: JSON.stringify({ model: modeloInicial, messages, temperature: 0.6, max_tokens: 2048 })
});
const dados = await resposta.json();
if (!resposta.ok) return { ok: false, status: resposta.status, texto: `Erro Cohere (${resposta.status}): ${dados.message || "Erro"}` };
atualizarInterfaceConta();
const blocos = dados.message?.content || [];
const texto = blocos.map(b => b.text || "").join("").trim();
return { ok: true, status: 200, texto: texto || dados.text || "Sem resposta." };
} catch (e) {
return { ok: false, status: 0, texto: "Erro de conexão com Cohere." };
}
}

async function consultarGemini(modeloInicial, anexosAtuais) {
const apiKeyAtiva = obterChaveAtiva("gemini");
if (!apiKeyAtiva) return { ok: false, status: 0, texto: `⚠️ Cole sua chave Gemini em "Chaves".` };
const contents = [];
const historico = conversas.slice(-14);
for (let i = 0; i < historico.length; i++) {
const msg = historico[i];
const ehUltima = (i === historico.length - 1 && msg.tipo === "usuario");
const parts = [{ text: msg.conteudoIA || msg.texto }];
if (ehUltima && anexosAtuais.length > 0) {
anexosAtuais.forEach(a => {
if ((a.categoria === "imagem" || a.categoria === "pdf") && a.base64) {
parts.push({ inlineData: { mimeType: a.mimeType, data: a.base64 } });
}
});
}
contents.push({ role: msg.tipo === "usuario" ? "user" : "model", parts });
}
try {
const endpoint = `https://generativelanguage.googleapis.com/v1beta/models/${encodeURIComponent(modeloInicial)}:generateContent?key=${encodeURIComponent(apiKeyAtiva)}`;
const resposta = await fetch(endpoint, {
method: "POST",
headers: { "Content-Type": "application/json" },
body: JSON.stringify({
systemInstruction: { parts: [{ text: montarSystemPrompt() }] },
contents,
generationConfig: { temperature: 0.6, maxOutputTokens: 2048 }
})
});
const dados = await resposta.json();
if (!resposta.ok) return { ok: false, status: resposta.status, texto: `Erro Gemini (${resposta.status}): ${dados.error?.message || "Erro"}` };
atualizarInterfaceConta();
const partes = dados.candidates?.[0]?.content?.parts || [];
const texto = partes.map(p => p.text || "").join("").trim();
return { ok: true, status: 200, texto: texto || "Sem resposta do Gemini." };
} catch (e) {
return { ok: false, status: 0, texto: "Erro de conexão com Gemini." };
}
}

async function consultarIA(anexosAtuais) {
const { provedor, modelo } = parseModelo(modeloSelecionado);
const resultado = await executarProvedor(provedor, modelo, anexosAtuais);
if (resultado.ok) return resultado.texto;
if (resultado.status === 429 || resultado.status >= 500) {
const candidatos = Object.keys(MODELO_PADRAO_POR_PROVEDOR).filter(p => p !== provedor && provedorDisponivel(p));
for (const alt of candidatos) {
const altValor = MODELO_PADRAO_POR_PROVEDOR[alt];
const altParsed = parseModelo(altValor);
const resAlt = await executarProvedor(altParsed.provedor, altParsed.modelo, anexosAtuais);
if (resAlt.ok) {
modeloSelecionado = altValor;
seletorModelo.value = modeloSelecionado;
localStorage.setItem(STORAGE_MODELO, modeloSelecionado);
atualizarInterfaceConta();
return `*(Alternado automaticamente para ${NOMES_PROVEDOR[alt]})*\n\n${resAlt.texto}`;
}
}
}
return resultado.texto;
}

seletorModelo.addEventListener("change", function () {
modeloSelecionado = seletorModelo.value;
localStorage.setItem(STORAGE_MODELO, modeloSelecionado);
atualizarInterfaceConta();
});

botaoNovoChat.addEventListener("click", function () {
if (!confirm("Iniciar novo chat? A conversa atual será limpa.")) return;
conversas = [];
anexosPendentes = [];
renderizarAnexosPendentes();
salvarHistorico();
mensagens.innerHTML = "";
const saudacao = nomeUsuario !== "Você"
? `Novo chat iniciado, ${nomeUsuario}! Envie sua dúvida ou anexe um arquivo.`
: "Novo chat iniciado! Envie sua dúvida ou anexe um arquivo.";
adicionarMensagem("ia", saudacao);
campoMensagem.focus();
});

botaoAbrirGroq.addEventListener("click", function () {
erroGroq.textContent = "";
nomeAlunoInput.value = nomeUsuario !== "Você" ? nomeUsuario : "";
Object.keys(inputsChave).forEach(p => { inputsChave[p].value = chavesPessoais[p] || ""; });
telaGroq.style.display = "flex";
nomeAlunoInput.focus();
});

botaoCancelarGroq.addEventListener("click", function () {
localStorage.setItem(STORAGE_ACESSO_LIVRE, String(Date.now() + TEMPO_ACESSO_LIVRE));
telaGroq.style.display = "none";
if (conversas.length === 0) {
adicionarMensagem("ia", "Olá! Eu sou o Teste IA K 01. Você está no modo Acesso Livre — pode perguntar ou anexar arquivos!");
}
campoMensagem.focus();
});

formGroq.addEventListener("submit", function (e) {
e.preventDefault();
const nomeDigitado = nomeAlunoInput.value.trim();
const groqDigitada = inputsChave.groq.value.trim();
if (nomeDigitado.length < 2) { erroGroq.textContent = "Digite seu nome para continuar."; return; }
if (groqDigitada && (!groqDigitada.startsWith("gsk_") || groqDigitada.length < 25)) {
erroGroq.textContent = "A chave Groq deve começar com gsk_... (ou deixe em branco).";
return;
}
nomeUsuario = nomeDigitado;
localStorage.setItem(STORAGE_NOME_ALUNO, nomeUsuario);
Object.keys(inputsChave).forEach(p => {
const val = inputsChave[p].value.trim();
chavesPessoais[p] = val;
if (val) localStorage.setItem(STORAGE_KEYS[p], val);
else localStorage.removeItem(STORAGE_KEYS[p]);
});
if (!chavesPessoais.groq) {
const conectados = provedoresComChavePessoal();
const outro = Object.keys(MODELO_PADRAO_POR_PROVEDOR).find(p => conectados.includes(p));
if (outro && !modeloSelecionado.startsWith(outro + ":")) {
modeloSelecionado = MODELO_PADRAO_POR_PROVEDOR[outro];
seletorModelo.value = modeloSelecionado;
localStorage.setItem(STORAGE_MODELO, modeloSelecionado);
}
}
erroGroq.textContent = "";
telaGroq.style.display = "none";
atualizarInterfaceConta();
const msg = provedoresComChavePessoal().length > 0
? `Olá, ${nomeUsuario}! Suas chaves pessoais foram conectadas.`
: `Olá, ${nomeUsuario}! Acesso iniciado. Como posso ajudar?`;
adicionarMensagem("ia", msg);
campoMensagem.focus();
});

botaoSair.addEventListener("click", function () {
if (!confirm("Sair da sessão e voltar à tela inicial?")) return;
Object.keys(chavesPessoais).forEach(p => {
chavesPessoais[p] = "";
inputsChave[p].value = "";
localStorage.removeItem(STORAGE_KEYS[p]);
});
nomeUsuario = "Você";
conversas = [];
anexosPendentes = [];
renderizarAnexosPendentes();
localStorage.removeItem(STORAGE_NOME_ALUNO);
localStorage.removeItem(STORAGE_CHAT);
localStorage.removeItem(STORAGE_ACESSO_LIVRE);
mensagens.innerHTML = "";
nomeAlunoInput.value = "";
erroGroq.textContent = "";
atualizarInterfaceConta();
telaGroq.style.display = "flex";
nomeAlunoInput.focus();
});

formChat.addEventListener("submit", async function (e) {
e.preventDefault();
if (!verificarAcessoLivre()) return;
const textoDigitado = campoMensagem.value.trim();
const anexosParaEnvio = [...anexosPendentes];
if ((!textoDigitado && anexosParaEnvio.length === 0) || respondendo) return;
const textoVisivel = textoDigitado || `Analise ${anexosParaEnvio.length > 1 ? "os arquivos anexados" : "o arquivo anexado"} detalhadamente.`;
const payload = montarTextoComArquivosTexto(textoVisivel, anexosParaEnvio);
respondendo = true;
botaoEnviar.disabled = true;
adicionarMensagem("usuario", textoVisivel, true, anexosParaEnvio, payload);
campoMensagem.value = "";
anexosPendentes = [];
renderizarAnexosPendentes();
ajustarAlturaCampo();
mostrarDigitando();
const respostaIA = await consultarIA(anexosParaEnvio);
removerDigitando();
adicionarMensagem("ia", respostaIA);
respondendo = false;
botaoEnviar.disabled = false;
campoMensagem.focus();
});

botaoExportar.addEventListener("click", function () {
if (conversas.length === 0) return;
const linhas = conversas.map(m => {
const autor = m.tipo === "usuario" ? nomeUsuario : "Teste IA K 01";
const info = (m.anexos && m.anexos.length > 0) ? `[Anexos: ${m.anexos.map(a => a.nome).join(", ")}]\n` : "";
return `[${autor}]:\n${info}${m.texto}\n`;
});
const blob = new Blob([linhas.join("\n----------------------------------------\n\n")], { type: "text/plain;charset=utf-8" });
const url = URL.createObjectURL(blob);
const a = document.createElement("a");
a.href = url;
a.download = `chat-${nomeUsuario.toLowerCase().replace(/\s+/g, "-")}.txt`;
a.click();
URL.revokeObjectURL(url);
});

function ajustarAlturaCampo() {
campoMensagem.style.height = "auto";
campoMensagem.style.height = Math.min(campoMensagem.scrollHeight, 140) + "px";
}
campoMensagem.addEventListener("input", ajustarAlturaCampo);
campoMensagem.addEventListener("keydown", function (e) {
if (e.key === "Enter" && !e.shiftKey) {
e.preventDefault();
formChat.requestSubmit();
}
});

window.addEventListener("load", function () {
Object.keys(STORAGE_KEYS).forEach(p => { chavesPessoais[p] = localStorage.getItem(STORAGE_KEYS[p]) || ""; });
nomeUsuario = localStorage.getItem(STORAGE_NOME_ALUNO) || "Você";
const modeloSalvo = localStorage.getItem(STORAGE_MODELO);
if (modeloSalvo) {
modeloSelecionado = modeloSalvo;
seletorModelo.value = modeloSelecionado;
}
atualizarInterfaceConta();
conversas = carregarHistorico();
if (conversas.length === 0) {
adicionarMensagem("ia", "Olá! Eu sou o Teste IA K 01, o assistente virtual do Carlos. Já estamos conectados — pergunte ou anexe arquivos.");
} else {
conversas.forEach(msg => adicionarMensagem(msg.tipo, msg.texto, false, msg.anexos || []));
}
if (!verificarAcessoLivre()) return;
campoMensagem.focus();
});

// Service Worker registration (PWA)
if ("serviceWorker" in navigator) {
navigator.serviceWorker.register("sw.js").catch(() => {});
}
</script>
</body>
</html>
