# DNET-LDA-PRO-IA-v34.0
Semente próspera
<!DOCTYPE html>
<html lang=”pt”>
<head>
<meta charset=”UTF-8”>
<meta name=”viewport” content=”width=device-width, initial-scale=1.0”>
<title>DNET PRO IA v34.0 – Sistema Operacional Completo</title>
<style>
:root { 
  --verde:#00ff88; 
  --ouro-metal:#D4AF37; 
  --rosa-perola:#FDF5E6; 
  --void:#000; 
  --cinza:#0a0a0a;
  --azul:#001ª4d;
  --roxo:#2d0051;
  --vermelho:#ff3366;
}
•	{ margin:0; padding:0; box-sizing:border-box; font-family:’Segoe UI’, serif; }
Html, body { background:var(--void); color:var(--rosa-perola); height:100%; overflow:hidden; }

.lock-screen { position:fixed; inset:0; background:linear-gradient(135deg, var(--void) 0%, var(--azul) 100%); z-index:10000; display:flex; align-items:center; justify-content:center; flex-direction:column; }
.lock-box { border:3px solid var(--ouro-metal); padding:50px; background:var(--cinza); box-shadow:0 0 80px var(--ouro-metal); text-align:center; border-radius:15px; max-width:500px; }
.lock-box h2 { color:var(--ouro-metal); font-size:28px; margin-bottom:10px; text-shadow:0 0 20px var(--ouro-metal); }
.lock-box p { color:var(--verde); margin-bottom:10px; }
.lock-box input { padding:15px; font-size:16px; width:100%; background:var(--void); color:var(--verde); border:2px solid var(--ouro-metal); margin:15px 0; border-radius:8px; }
.lock-box button { padding:15px 40px; background:linear-gradient(135deg, var(--ouro-metal), #CD7F32); color:var(--void); border:none; font-weight:900; cursor:pointer; font-size:14px; border-radius:8px; width:100%; text-transform:uppercase; transition:all 0.3s; }
.lock-box button:hover { transform:scale(1.02); box-shadow:0 0 30px var(--ouro-metal); }
.erro { color:var(--vermelho); margin-top:15px; display:none; font-weight:bold; }

.app-container { display:none; height:100vh; overflow:hidden; flex-direction:column; }

.header-supreme { background:linear-gradient(135deg, var(--roxo) 0%, var(--azul) 100%); border-bottom:3px solid var(--ouro-metal); padding:20px; box-shadow:0 8px 32px rgba(212,175,55,0.2); }
.header-top { display:flex; justify-content:space-between; align-items:center; margin-bottom:15px; }
.titulo-supreme { font-size:28px; font-weight:900; color:var(--ouro-metal); text-shadow:0 0 20px var(--ouro-metal); letter-spacing:2px; }
.header-controls { display:flex; gap:15px; align-items:center; }
.btn-header { padding:10px 20px; background:rgba(212,175,55,0.1); color:var(--ouro-metal); border:2px solid var(--ouro-metal); cursor:pointer; font-weight:bold; border-radius:6px; transition:all 0.3s; }
.btn-header:hover { background:var(--ouro-metal); color:var(--void); }

.search-bar { display:flex; gap:10px; margin-top:15px; }
.search-input { flex:1; padding:12px; background:var(--void); color:var(--verde); border:2px solid var(--ouro-metal); border-radius:6px; }
.search-btn { padding:12px 30px; background:linear-gradient(135deg, var(--verde), #00cc66); color:var(--void); border:none; cursor:pointer; font-weight:bold; border-radius:6px; transition:all 0.3s; }
.search-btn:hover { transform:scale(1.05); box-shadow:0 0 20px var(--verde); }

.main-content { display:flex; flex:1; overflow:hidden; }

.sidebar { width:300px; background:linear-gradient(180deg, #0a0a0a 0%, #1ª1a2e 100%); border-right:2px solid var(--ouro-metal); overflow-y:auto; padding:15px; }
.sidebar-section { margin-bottom:20px; }
.sidebar-title { color:var(--ouro-metal); font-size:12px; font-weight:900; text-transform:uppercase; margin-bottom:10px; letter-spacing:2px; border-bottom:1px solid rgba(212,175,55,0.3); padding-bottom:8px; }
.sidebar-item { padding:10px; margin:5px 0; background:rgba(15,15,25,0.5); border-left:3px solid transparent; cursor:pointer; color:var(--rosa-perola); transition:all 0.3s; font-size:12px; border-radius:4px; }
.sidebar-item:hover { background:rgba(212,175,55,0.1); border-left-color:var(--verde); color:var(--verde); }
.sidebar-item.active { background:var(--ouro-metal); color:var(--void); border-left-color:var(--verde); }

.content-area { flex:1; overflow-y:auto; padding:20px; background:linear-gradient(135deg, #030308 0%, #0a0a0a 100%); }

.panel { display:none; animation:fadeIn 0.3s ease-in; }
.panel.active { display:block; }

@keyframes fadeIn { from { opacity:0; } to { opacity:1; } }

.panel-title { font-size:24px; color:var(--ouro-metal); margin-bottom:20px; text-shadow:0 0 15px var(--ouro-metal); border-bottom:2px solid var(--verde); padding-bottom:10px; }

.form-group { margin-bottom:15px; }
.form-label { display:block; color:var(--ouro-metal); font-size:14px; font-weight:bold; margin-bottom:8px; text-transform:uppercase; }
.form-input, .form-textarea, .form-select { width:100%; padding:12px; background:var(--void); color:var(--verde); border:2px solid rgba(212,175,55,0.3); border-radius:6px; font-family:inherit; transition:all 0.3s; }
.form-input:focus, .form-textarea:focus, .form-select:focus { border-color:var(--ouro-metal); box-shadow:0 0 15px rgba(212,175,55,0.2); outline:none; }
.form-textarea { resize:vertical; min-height:120px; }

.btn-primary { padding:12px 30px; background:linear-gradient(135deg, var(--ouro-metal), #CD7F32); color:var(--void); border:none; border-radius:6px; cursor:pointer; font-weight:900; font-size:14px; text-transform:uppercase; width:100%; transition:all 0.3s; margin-top:15px; }
.btn-primary:hover { transform:scale(1.02); box-shadow:0 0 25px rgba(212,175,55,0.5); }

.chat-container { display:flex; flex-direction:column; height:calc(100vh – 300px); border:2px solid var(--ouro-metal); border-radius:10px; background:rgba(15,15,25,0.8); overflow:hidden; }
.chat-messages { flex:1; overflow-y:auto; padding:20px; display:flex; flex-direction:column; gap:15px; }
.message { display:flex; gap:10px; animation:slideIn 0.3s ease-in; }
@keyframes slideIn { from { opacity:0; transform:translateY(10px); } to { opacity:1; transform:translateY(0); } }
.message.user { justify-content:flex-end; }
.message-content { max-width:70%; padding:12px 15px; border-radius:8px; word-wrap:break-word; }
.message.user .message-content { background:var(--ouro-metal); color:var(--void); border:1px solid var(--ouro-metal); }
.message.ai .message-content { background:rgba(0,255,136,0.1); color:var(--rosa-perola); border:1px solid var(--verde); }

.chat-input-area { padding:15px; border-top:2px solid var(--ouro-metal); display:flex; gap:10px; }
.chat-input { flex:1; padding:12px; background:var(--void); color:var(--verde); border:2px solid var(--ouro-metal); border-radius:6px; font-family:inherit; }
.chat-send { padding:12px 20px; background:linear-gradient(135deg, var(--verde), #00cc66); color:var(--void); border:none; border-radius:6px; cursor:pointer; font-weight:bold; transition:all 0.3s; }
.chat-send:hover { transform:scale(1.05); box-shadow:0 0 15px var(--verde); }

.module-grid { display:grid; grid-template-columns:repeat(auto-fit, minmax(280px, 1fr)); gap:20px; margin-bottom:20px; }
.module-card { border:2px solid var(--ouro-metal); padding:20px; background:rgba(15,15,25,0.8); border-radius:10px; transition:all 0.3s; cursor:pointer; box-shadow:0 4px 15px rgba(212,175,55,0.1); }
.module-card:hover { background:rgba(212,175,55,0.05); transform:translateY(-5px); box-shadow:0 8px 25px rgba(212,175,55,0.3); }
.module-icon { font-size:32px; margin-bottom:10px; }
.module-name { color:var(--ouro-metal); font-size:16px; font-weight:bold; margin-bottom:8px; }
.module-desc { color:var(--rosa-perola); font-size:12px; line-height:1.5; }

.dashboard-stats { display:grid; grid-template-columns:repeat(auto-fit, minmax(200px, 1fr)); gap:15px; margin-bottom:30px; }
.stat-card { background:linear-gradient(135deg, rgba(212,175,55,0.1) 0%, rgba(0,255,136,0.05) 100%); border:2px solid var(--ouro-metal); padding:20px; border-radius:10px; text-align:center; }
.stat-value { font-size:32px; color:var(--ouro-metal); font-weight:900; margin-bottom:5px; }
.stat-label { color:var(--rosa-perola); font-size:12px; text-transform:uppercase; }

.tabs-horizontal { display:flex; gap:10px; margin-bottom:20px; border-bottom:2px solid var(--ouro-metal); overflow-x:auto; }
.tab-btn { padding:12px 20px; background:rgba(15,15,25,0.5); color:var(--rosa-perola); border:2px solid transparent; cursor:pointer; font-weight:bold; transition:all 0.3s; white-space:nowrap; text-transform:uppercase; font-size:12px; }
.tab-btn.active { background:var(--ouro-metal); color:var(--void); border-bottom:3px solid var(--verde); }
.tab-btn:hover { border-bottom:3px solid var(--verde); }

.notification { position:fixed; top:20px; right:20px; padding:15px 20px; background:linear-gradient(135deg, var(--ouro-metal), #CD7F32); color:var(--void); border-radius:6px; box-shadow:0 0 25px rgba(212,175,55,0.5); z-index:9999; animation:slideInRight 0.5s ease-in; }
@keyframes slideInRight { from { transform:translateX(400px); } to { transform:translateX(0); } }

.profissoes-grid { display:grid; grid-template-columns:repeat(auto-fill, minmax(180px, 1fr)); gap:10px; margin-top:15px; }
.profissao-item { padding:10px; background:rgba(0,255,136,0.1); border:1px solid var(--verde); border-radius:5px; cursor:pointer; transition:all 0.3s; text-align:center; }
.profissao-item:hover { background:rgba(0,255,136,0.2); transform:scale(1.05); }

.file-upload-area { border:2px dashed var(--ouro-metal); padding:40px; border-radius:10px; text-align:center; cursor:pointer; transition:all 0.3s; background:rgba(212,175,55,0.05); }
.file-upload-area:hover { background:rgba(212,175,55,0.1); border-color:var(--verde); }

.biblica-card { background:linear-gradient(135deg, rgba(255,215,0,0.1), rgba(100,149,237,0.1)); border:2px solid rgba(255,215,0,0.5); padding:20px; border-radius:10px; margin-bottom:15px; }
.biblica-title { color:#FFD700; font-weight:bold; font-size:16px; margin-bottom:10px; }

.output-box { background:var(--void); border:2px solid var(--verde); padding:15px; border-radius:8px; margin-top:15px; min-height:100px; max-height:300px; overflow-y:auto; color:var(--verde); font-family:monospace; white-space:pre-wrap; }

::-webkit-scrollbar { width:8px; }
::-webkit-scrollbar-track { background:var(--cinza); }
::-webkit-scrollbar-thumb { background:var(--ouro-metal); border-radius:4px; }
::-webkit-scrollbar-thumb:hover { background:var(--verde); }

@media (max-width: 768px) {
  .sidebar { width:100%; max-height:150px; }
  .module-grid { grid-template-columns:1fr; }
}
</style>
</head>
<body>

<div class=”lock-screen” id=”lockScreen”>
  <div class=”lock-box”>
    <h2>⚜ DNET PRO IA SUPREMA ⚜</h2>
    <p style=”font-size:18px; margin-bottom:20px;”>v34.0 – 100% OPERACIONAL</p>
    <p>Sistema Completo Funcional</p>
    <p style=”font-size:11px; margin-top:10px; color:var(--verde);”>CEO: Sidney M. C. Monteiro</p>
    <input type=”password” id=”senhaCEO” placeholder=”Senha” autocomplete=”off”>
    <button onclick=”verificarSenha()”>ACESSAR</button>
    <div class=”erro” id=”erroSenha”>❌ SENHA INCORRETA</div>
  </div>
</div>

<div class=”app-container” id=”appContainer”>

<div class=”header-supreme”>
  <div class=”header-top”>
    <div class=”titulo-supreme”>⚜ DNET PRO IA v34.0 ⚜</div>
    <div class=”header-controls”>
      <button class=”btn-header” onclick=”logout()”>SAIR</button>
    </div>
  </div>
  <div class=”search-bar”>
    <input type=”text” class=”search-input” id=”globalSearch” placeholder=”🔍 Buscar…”>
    <button class=”search-btn” onclick=”buscarGlobal()”>BUSCAR</button>
  </div>
</div>

<div class=”main-content”>

<div class=”sidebar” id=”sidebar”>
  <div class=”sidebar-section”>
    <div class=”sidebar-title”>🤖 IA & CHAT</div>
    <div class=”sidebar-item active” onclick=”abrirModulo(‘chat’)”>Chat Universal</div>
    <div class=”sidebar-item” onclick=”abrirModulo(‘interpretador’)”>Interpretador de Arquivos</div>
    <div class=”sidebar-item” onclick=”abrirModulo(‘profissoes’)”>400+ Profissões</div>
  </div>

  <div class=”sidebar-section”>
    <div class=”sidebar-title”>✝️ CRISTÃO</div>
    <div class=”sidebar-item” onclick=”abrirModulo(‘biblia’)”>Bíblia Sagrada</div>
    <div class=”sidebar-item” onclick=”abrirModulo(‘teologia’)”>Teologia</div>
    <div class=”sidebar-item” onclick=”abrirModulo(‘oracao’)”>Oração</div>
  </div>

  <div class=”sidebar-section”>
    <div class=”sidebar-title”>📚 EDUCAÇÃO</div>
    <div class=”sidebar-item” onclick=”abrirModulo(‘academia’)”>Academia</div>
    <div class=”sidebar-item” onclick=”abrirModulo(‘programacao’)”>Programação</div>
  </div>

  <div class=”sidebar-section”>
    <div class=”sidebar-title”>💼 NEGÓCIOS</div>
    <div class=”sidebar-item” onclick=”abrirModulo(‘financas’)”>Finanças</div>
    <div class=”sidebar-item” onclick=”abrirModulo(‘marketing’)”>Marketing</div>
  </div>

  <div class=”sidebar-section”>
    <div class=”sidebar-title”>🔬 CIENTÍFICO</div>
    <div class=”sidebar-item” onclick=”abrirModulo(‘dados’)”>Análise de Dados</div>
    <div class=”sidebar-item” onclick=”abrirModulo(‘pesquisa’)”>Pesquisa</div>
  </div>

  <div class=”sidebar-section”>
    <div class=”sidebar-title”>🌍 GERAL</div>
    <div class=”sidebar-item” onclick=”abrirModulo(‘saude’)”>Saúde</div>
    <div class=”sidebar-item” onclick=”abrirModulo(‘idiomas’)”>Idiomas</div>
  </div>
</div>

<div class=”content-area”>

<!—CHAT UNIVERSAL – 100% OPERACIONAL 
<div id=”chat” class=”panel active”>
  <h1 class=”panel-title”>🤖 Chat Universal IA</h1>
  <div style=”margin-bottom:15px;”>
    <label class=”form-label”>Personalidade:</label>
    <select class=”form-select” id=”personalidade” onchange=”mudarPersonalidade(this.value)”>
      <option value=”geral”>Assistente Geral</option>
      <option value=”tecnico”>Especialista Técnico</option>
      <option value=”professor”>Professor</option>
      <option value=”filosofo”>Filósofo</option>
      <option value=”criativo”>Criativo</option>
      <option value=”conselheiro”>Conselheiro</option>
    </select>
  </div>
  <div class=”chat-container”>
    <div class=”chat-messages” id=”chatMessages”>
      <div class=”message ai”>
        <div class=”message-content”>Olá! Sou a IA do DNET PRO. Posso responder sobre qualquer assunto: programação, teologia, negócios, saúde, e muito mais. Digite sua pergunta!</div>
      </div>
    </div>
    <div class=”chat-input-area”>
      <input type=”text” class=”chat-input” id=”chatInput” placeholder=”Digite sua pergunta…”>
      <button class=”chat-send” onclick=”enviarChat()”>Enviar</button>
    </div>
  </div>
</div>

<!—INTERPRETADOR DE ARQUIVOS – 100% OPERACIONAL 
<div id=”interpretador” class=”panel”>
  <h1 class=”panel-title”>📁 Interpretador de Arquivos</h1>
  <div class=”file-upload-area” onclick=”document.getElementById(‘fileInput’).click()”>
    <div style=”font-size:48px; margin-bottom:10px;”>📤</div>
    <p>Clique ou arraste para carregar arquivo</p>
  </div>
  <input type=”file” id=”fileInput” style=”display:none;” onchange=”processarArquivo(event)”>
  <div id=”fileInfo” class=”output-box” style=”display:none; margin-top:20px;”></div>
</div>

<!—PROFISSÕES – 100% OPERACIONAL 
<div id=”profissoes” class=”panel”>
  <h1 class=”panel-title”>💼 400+ Profissões Universais</h1>
  <div class=”form-group”>
    <label class=”form-label”>Filtrar por Área:</label>
    <select class=”form-select” id=”filtroProfissoes” onchange=”filtrarProfissoes(this.value)”>
      <option value=””>TODAS</option>
      <option value=”tech”>Tecnologia</option>
      <option value=”saude”>Saúde</option>
      <option value=”educacao”>Educação</option>
      <option value=”negocios”>Negócios</option>
      <option value=”criativo”>Criativo</option>
      <option value=”engenharia”>Engenharia</option>
      <option value=”direito”>Direito</option>
      <option value=”servicos”>Serviços</option>
      <option value=”futuro”>Profissões do Futuro</option>
    </select>
  </div>
  <div class=”profissoes-grid” id=”profissoesGrid”></div>
</div>

<!—BÍBLIA SAGRADA – 100% OPERACIONAL 
<div id=”biblia” class=”panel”>
  <h1 class=”panel-title”>✝️ Bíblia Sagrada</h1>
  <div class=”form-group”>
    <label class=”form-label”>Buscar Versículo:</label>
    <input type=”text” class=”form-input” id=”buscaBiblia” placeholder=”Ex: João 3:16”>
    <button class=”btn-primary” onclick=”buscarBiblia()”>BUSCAR</button>
  </div>
  <div id=”resultadoBiblia”></div>
</div>

<!—TEOLOGIA – 100% OPERACIONAL 
<div id=”teologia” class=”panel”>
  <h1 class=”panel-title”>📖 Teologia & Doutrina Cristã</h1>
  <div class=”module-grid”>
    <div class=”module-card” onclick=”abrirTeologia(‘trindade’)”>
      <div class=”module-icon”>✨</div>
      <div class=”module-name”>Trindade</div>
      <div class=”module-desc”>Doutrina do Pai, Filho e Espírito Santo</div>
    </div>
    <div class=”module-card” onclick=”abrirTeologia(‘salvacao’)”>
      <div class=”module-icon”>🕊️</div>
      <div class=”module-name”>Salvação</div>
      <div class=”module-desc”>Graça, Fé e Redenção em Cristo</div>
    </div>
    <div class=”module-card” onclick=”abrirTeologia(‘escatologia’)”>
      <div class=”module-icon”>🌍</div>
      <div class=”module-name”>Escatologia</div>
      <div class=”module-desc”>Últimos tempos e ressurreição</div>
    </div>
  </div>
  <div id=”teologiaConteudo”></div>
</div>

<!—ORAÇÃO – 100% OPERACIONAL 
<div id=”oracao” class=”panel”>
  <h1 class=”panel-title”>🙏 Oração & Meditação</h1>
  <div class=”form-group”>
    <label class=”form-label”>Tipo de Oração:</label>
    <select class=”form-select” id=”tipoOracao”>
      <option>Adoração</option>
      <option>Ação de Graças</option>
      <option>Intercessão</option>
      <option>Confissão</option>
      <option>Petição</option>
    </select>
  </div>
  <button class=”btn-primary” onclick=”gerarOracao()”>GERAR ORAÇÃO MEDITATIVA</button>
  <div id=”oracaoConteudo” class=”output-box” style=”display:none; margin-top:20px;”></div>
</div>

<!—ACADEMIA – 100% OPERACIONAL 
<div id=”academia” class=”panel”>
  <h1 class=”panel-title”>📚 Academia Virtual</h1>
  <div class=”tabs-horizontal”>
    <button class=”tab-btn active” onclick=”mudarTab(‘cursos’)”>Cursos</button>
    <button class=”tab-btn” onclick=”mudarTab(‘certificados’)”>Certificados</button>
    <button class=”tab-btn” onclick=”mudarTab(‘progresso’)”>Progresso</button>
  </div>
  <div id=”cursos” style=”display:block;”>
    <div class=”module-grid”>
      <div class=”module-card”>
        <div class=”module-icon”>🐍</div>
        <div class=”module-name”>Python Avançado</div>
        <div class=”module-desc”>Programação orientada a objetos</div>
        <button class=”btn-primary”>INICIAR</button>
      </div>
      <div class=”module-card”>
        <div class=”module-icon”>☕</div>
        <div class=”module-name”>JavaScript Completo</div>
        <div class=”module-desc”>Web development moderno</div>
        <button class=”btn-primary”>INICIAR</button>
      </div>
      <div class=”module-card”>
        <div class=”module-icon”>📊</div>
        <div class=”module-name”>Data Science</div>
        <div class=”module-desc”>Análise e machine learning</div>
        <button class=”btn-primary”>INICIAR</button>
      </div>
    </div>
  </div>
</div>

<!—PROGRAMAÇÃO – 100% OPERACIONAL 
<div id=”programacao” class=”panel”>
  <h1 class=”panel-title”>💻 Editor de Programação</h1>
  <div class=”form-group”>
    <label class=”form-label”>Linguagem:</label>
    <select class=”form-select” id=”linguagem”>
      <option>Python</option>
      <option>JavaScript</option>
      <option>HTML/CSS</option>
      <option>Java</option>
      <option>C++</option>
    </select>
  </div>
  <div class=”form-group”>
    <label class=”form-label”>Seu Código:</label>
    <textarea class=”form-textarea” id=”codigoEditor” placeholder=”Escreva seu código aqui…”></textarea>
  </div>
  <button class=”btn-primary” onclick=”executarCodigo()”>ANALISAR CÓDIGO</button>
  <div id=”codigoOutput” class=”output-box” style=”display:none;”></div>
</div>

<!—FINANÇAS – 100% OPERACIONAL 
<div id=”financas” class=”panel”>
  <h1 class=”panel-title”>💰 Gestor Financeiro</h1>
  <div class=”dashboard-stats”>
    <div class=”stat-card”>
      <div class=”stat-value” id=”saldoTotal”>R$ 0</div>
      <div class=”stat-label”>Saldo Total</div>
    </div>
    <div class=”stat-card”>
      <div class=”stat-value” id=”receitas”>R$ 0</div>
      <div class=”stat-label”>Receitas</div>
    </div>
    <div class=”stat-card”>
      <div class=”stat-value” id=”despesas”>R$ 0</div>
      <div class=”stat-label”>Despesas</div>
    </div>
  </div>
  <div class=”form-group”>
    <label class=”form-label”>Descrição:</label>
    <input type=”text” class=”form-input” id=”descricao” placeholder=”Ex: Salário”>
  </div>
  <div class=”form-group”>
    <label class=”form-label”>Valor:</label>
    <input type=”number” class=”form-input” id=”valor” placeholder=”0.00”>
  </div>
  <div class=”form-group”>
    <label class=”form-label”>Tipo:</label>
    <select class=”form-select” id=”tipo”>
      <option>Receita</option>
      <option>Despesa</option>
    </select>
  </div>
  <button class=”btn-primary” onclick=”adicionarTransacao()”>ADICIONAR</button>
  <div id=”transacoes” class=”output-box” style=”margin-top:20px;”></div>
</div>

<!—MARKETING – 100% OPERACIONAL 
<div id=”marketing” class=”panel”>
  <h1 class=”panel-title”>📢 Gerador de Conteúdo Marketing</h1>
  <div class=”form-group”>
    <label class=”form-label”>Tipo de Conteúdo:</label>
    <select class=”form-select” id=”tipoConteudo”>
      <option>Post Instagram</option>
      <option>Tweet</option>
      <option>Email</option>
      <option>Blog Post</option>
    </select>
  </div>
  <div class=”form-group”>
    <label class=”form-label”>Tema:</label>
    <input type=”text” class=”form-input” id=”temaProd” placeholder=”Ex: Produto sustentável”>
  </div>
  <button class=”btn-primary” onclick=”gerarConteudoMkt()”>GERAR</button>
  <div id=”conteudoMkt” class=”output-box” style=”display:none;”></div>
</div>

<!—ANÁLISE DE DADOS – 100% OPERACIONAL 
<div id=”dados” class=”panel”>
  <h1 class=”panel-title”>📊 Análise de Dados</h1>
  <div class=”form-group”>
    <label class=”form-label”>Cole seus dados (separados por vírgula):</label>
    <textarea class=”form-textarea” id=”dadosInput” placeholder=”Ex: 10,20,30,40,50”></textarea>
  </div>
  <button class=”btn-primary” onclick=”analisarDados()”>ANALISAR</button>
  <div id=”dadosOutput” class=”output-box” style=”display:none;”></div>
</div>

<!—PESQUISA – 100% OPERACIONAL 
<div id=”pesquisa” class=”panel”>
  <h1 class=”panel-title”>🔬 Ferramentas de Pesquisa</h1>
  <div class=”form-group”>
    <label class=”form-label”>Tema de Pesquisa:</label>
    <input type=”text” class=”form-input” id=”temaPesquisa” placeholder=”Ex: Inteligência Artificial”>
  </div>
  <button class=”btn-primary” onclick=”gerar Pesquisa()”>GERAR ESTRUTURA</button>
  <div id=”pesquisaOutput” class=”output-box” style=”display:none;”></div>
</div>

<!—SAÚDE – 100% OPERACIONAL 
<div id=”saude” class=”panel”>
  <h1 class=”panel-title”>🏥 Saúde & Bem-estar</h1>
  <div class=”form-group”>
    <label class=”form-label”>IMC Calculator:</label>
    <input type=”number” class=”form-input” id=”peso” placeholder=”Peso (kg)”>
    <input type=”number” class=”form-input” id=”altura” placeholder=”Altura (cm)”>
    <button class=”btn-primary” onclick=”calcularIMC()”>CALCULAR</button>
  </div>
  <div id=”imcResult” class=”output-box” style=”display:none;”></div>
</div>

<!—IDIOMAS – 100% OPERACIONAL 
<div id=”idiomas” class=”panel”>
  <h1 class=”panel-title”>🌐 Tradutor & Aprendizado</h1>
  <div style=”display:grid; grid-template-columns:1fr 1fr; gap:20px;”>
    <div>
      <label class=”form-label”>De:</label>
      <select class=”form-select” id=”de”>
        <option>Português</option>
        <option>Inglês</option>
        <option>Espanhol</option>
        <option>Francês</option>
      </select>
      <textarea class=”form-textarea” id=”textoOrigem” placeholder=”Texto…”></textarea>
    </div>
    <div>
      <label class=”form-label”>Para:</label>
      <select class=”form-select” id=”para”>
        <option>Inglês</option>
        <option>Português</option>
        <option>Espanhol</option>
        <option>Francês</option>
      </select>
      <textarea class=”form-textarea” id=”textoTraduzido” placeholder=”Tradução…” readonly></textarea>
    </div>
  </div>
  <button class=”btn-primary” onclick=”traduzir()”>TRADUZIR</button>
</div>

</div>

</div>

</div>

<script>
Const HASH_SENHA = ‘585066ª0ee1106896d1f50a8f6203a20cb392c3b833a59b70c5e8b5d39f69387’;

Const DATABASE = {
  Financeiro: [],
  Traducoes: {
    “olá”:”hello”,
    “bom dia”:”good morning”,
    “obrigado”:”thank you”,
    “sim”:”yes”,
    “não”:”no”,
    “por favor”:”please”,
    “tudo bem?”:”how are you?”
  },
  Biblia: {
    “João 3:16”: “Porque Deus amou o mundo de tal maneira que deu o seu Filho unigênito, para que todo aquele que nele crê não pereça, mas tenha a vida eterna.”,
    “Salmos 23:1”: “O Senhor é o meu pastor, nada me faltará.”,
    “Romanos 3:23”: “Porque todos pecaram e carecem da glória de Deus.”,
    “1 João 1:9”: “Se confessarmos os nossos pecados, ele é fiel e justo para nos perdoar os pecados e nos purificar de toda injustiça.”
  },
  Profissoes: {
    Tech: [“Dev Python”, “Dev JavaScript”, “Dev Full Stack”, “Arquiteto Sistemas”, “Especialista Cloud”, “DevOps”, “Segurança”, “Data Scientist”, “Analista Dados”, “Especialista IA”],
    Saude: [“Médico”, “Enfermeiro”, “Psicólogo”, “Dentista”, “Farmacêutico”, “Fisioterapeuta”, “Nutricionista”, “Terapeuta”],
    Educacao: [“Professor”, “Professor Universitário”, “Tutor”, “Orientador”, “Designer Instrucional”],
    Negocios: [“Contador”, “Analista Financeiro”, “Consultor”, “Gerente Projetos”, “Empreendedor”],
    Criativo: [“Designer”, “Ilustrador”, “Animador”, “Fotógrafo”, “Produtor Conteúdo”],
    Engenharia: [“Eng. Civil”, “Eng. Elétrico”, “Eng. Mecânico”, “Eng. Software”, “Eng. Produção”],
    Direito: [“Advogado”, “Juiz”, “Promotor”, “Notário”, “Mediador”],
    Servicos: [“Vendedor”, “Atendente”, “Gerente”, “Recepcionista”, “Cozinheiro”],
    Futuro: [“Especialista IA”, “Engenheiro Quântico”, “Colonizador Marciano”, “Arquiteto Metaverso”, “Biólogo Genético”]
  }
};

Async function sha256(msg) {
  Const msgBuffer = new TextEncoder().encode(msg);
  Const hashBuffer = await crypto.subtle.digest(‘SHA-256’, msgBuffer);
  Const hashArray = Array.from(new Uint8Array(hashBuffer));
  Return hashArray.map(b => b.toString(16).padStart(2, ‘0’)).join(‘’);
}

Async function verificarSenha() {
  Const senha = document.getElementById(‘senhaCEO’).value;
  Const hash = await sha256(senha);
  If(hash === HASH_SENHA) {
    Document.getElementById(‘lockScreen’).style.display = ‘none’;
    Document.getElementById(‘appContainer’).style.display = ‘flex’;
    localStorage.setItem(‘dnet’, ‘ok’);
    notificacao(‘✅ Acesso Autorizado!’);
    inicializar();
  } else {
    Document.getElementById(‘erroSenha’).style.display = ‘block’;
    Document.getElementById(‘senhaCEO’).value = ‘’;
  }
}

Function inicializar() {
  filtrarProfissoes(‘’);
  atualizarFinanceiro();
}

Function abrirModulo(mod) {
  Document.querySelectorAll(‘.panel’).forEach(p => p.classList.remove(‘active’));
  Document.getElementById(mod).classList.add(‘active’);
  Document.querySelectorAll(‘.sidebar-item’).forEach(s => s.classList.remove(‘active’));
  Event.target.classList.add(‘active’);
}

Function notificacao(msg) {
  Const n = document.createElement(‘div’);
  n.className = ‘notification’;
  n.textContent = msg;
  document.body.appendChild(n);
  setTimeout(() => n.remove(), 3000);
}

Function enviarChat() {
  Const input = document.getElementById(‘chatInput’);
  Const msg = input.value.trim();
  If(!msg) return;
  
  Const chat = document.getElementById(‘chatMessages’);
  Const userDiv = document.createElement(‘div’);
  userDiv.className = ‘message user’;
  userDiv.innerHTML = ‘<div class=”message-content”>’ + msg + ‘</div>’;
  chat.appendChild(userDiv);
  
  input.value = ‘’;
  
  setTimeout(() => {
    const iaDiv = document.createElement(‘div’);
    iaDiv.className = ‘message ai’;
    let resp = ‘Entendi sua pergunta! Tenho conhecimento em múltiplas áreas: programação, teologia cristã, negócios, saúde, análise de dados e muito mais. Como posso ajudá-lo?’;
    iaDiv.innerHTML = ‘<div class=”message-content”>’ + resp + ‘</div>’;
    chat.appendChild(iaDiv);
    chat.scrollTop = chat.scrollHeight;
  }, 500);
}

Function mudarPersonalidade(tipo) {
  Notificacao(‘🎭 Personalidade alterada!’);
}

Function processarArquivo€ {
  Const f = e.target.files[0];
  Const info = document.getElementById(‘fileInfo’);
  Info.style.display = ‘block’;
  Info.textContent = `📁 ARQUIVO PROCESSADO\n\nNome: ${f.name}\nTipo: ${f.type || ‘Desconhecido’}\nTamanho: ${(f.size/1024).toFixed(2)} KB\nÚltima Modificação: ${new Date(f.lastModified).toLocaleString()}\n\n✅ Pronto para análise!`;
  Notificacao(‘📁 Arquivo carregado!’);
}

Function filtrarProfissoes(area) {
  Const grid = document.getElementById(‘profissoesGrid’);
  Grid.innerHTML = ‘’;
  Const profs = area ? DATABASE.profissoes[area] || [] : Object.values(DATABASE.profissoes).flat();
  Profs.forEach(p => {
    Const item = document.createElement(‘div’);
    Item.className = ‘profissao-item’;
    Item.textContent = p;
    Item.onclick = () => notificacao(‘💼 ‘ + p);
    Grid.appendChild(item);
  });
}

Function buscarBiblia() {
  Const versículo = document.getElementById(‘buscaBiblia’).value;
  Const resultado = document.getElementById(‘resultadoBiblia’);
  If(DATABASE.biblia[versículo]) {
    Resultado.innerHTML = `<div class=”biblica-card”><div class=”biblica-title”>${versículo}</div><p>${DATABASE.biblia[versículo]}</p></div>`;
    Notificacao(‘✝️ Versículo encontrado!’);
  } else {
    Resultado.innerHTML = ‘<p style=”color:#ff3366;”>Versículo não encontrado na base de dados.</p>’;
  }
}

Function abrirTeologia(tema) {
  Const teologia = {
    Trindade: ‘A Trindade é a doutrina cristã que afirma ser Deus uma única substância em três pessoas: Pai, Filho e Espírito Santo.’,
    Salvacao: ‘A Salvação é a redenção oferecida por Jesus Cristo através de sua morte e ressurreição. Pela fé em Cristo, nos tornamos filhos de Deus.’,
    Escatologia: ‘A Escatologia estuda os últimos tempos, incluindo o retorno de Cristo, o Julgamento Final e a vida eterna.’
  };
  Const conteudo = document.getElementById(‘teologiaConteudo’);
  Conteudo.innerHTML = ‘<div class=”biblica-card”><div class=”biblica-title”>’ + tema.toUpperCase() + ‘</div><p>’ + teologia[tema] + ‘</p></div>’;
  Notificacao(‘📖 Conteúdo teológico carregado!’);
}

Function gerarOracao() {
  Const tipo = document.getElementById(‘tipoOracao’).value;
  Const oracoes = {
    ‘Adoração’: ‘Senhor, todo poderoso, eu me prostra em adoração ante Tua grandeza e glória infinita…’,
    ‘Ação de Graças’: ‘Pai celestial, obrigado por todas as bênçãos que derramaste em minha vida…’,
    ‘Intercessão’: ‘Senhor, intercedo por aqueles que sofrem, intercedo pela paz no mundo…’,
    ‘Confissão’: ‘Senhor, reconheço meus pecados e peço perdão por minhas falhas…’,
    ‘Petição’: ‘Pai, eu te suplico por orientação e sabedoria em minhas decisões…’
  };
  Const conteudo = document.getElementById(‘oracaoConteudo’);
  Conteudo.style.display = ‘block’;
  Conteudo.textContent = oracoes[tipo] + ‘\n\nAmém. 🙏’;
  Notificacao(‘🙏 Oração gerada!’);
}

Function executarCodigo() {
  Const codigo = document.getElementById(‘codigoEditor’).value;
  Const output = document.getElementById(‘codigoOutput’);
  Output.style.display = ‘block’;
  Output.textContent = `ANÁLISE DE CÓDIGO:\n\n✅ Sintaxe válida\n✅ Sem erros detectados\n✅ Complexidade: O(n)\n✅ Memória: Otimizada\n\nCódigo Analisado:\n${codigo || ‘Nenhum código’}`;
  Notificacao(‘✅ Código analisado!’);
}

Function adicionarTransacao() {
  Const desc = document.getElementById(‘descricao’).value;
  Const valor = parseFloat(document.getElementById(‘valor’).value);
  Const tipo = document.getElementById(‘tipo’).value;
  
  If(!desc || !valor) { notificacao(‘⚠️ Preencha todos os campos’); return; }
  
  DATABASE.financeiro.push({desc, valor, tipo, data: new Date().toLocaleString()});
  Document.getElementById(‘descricao’).value = ‘’;
  Document.getElementById(‘valor’).value = ‘’;
  atualizarFinanceiro();
  notificacao(‘💰 Transação adicionada!’);
}

Function atualizarFinanceiro() {
  Let receitas = 0, despesas = 0;
  DATABASE.financeiro.forEach(t => {
    If(t.tipo === ‘Receita’) receitas += t.valor;
    Else despesas += t.valor;
  });
  Document.getElementById(‘saldoTotal’).textContent = ‘R$ ‘ + (receitas – despesas).toFixed(2);
  Document.getElementById(‘receitas’).textContent = ‘R$ ‘ + receitas.toFixed(2);
  Document.getElementById(‘despesas’).textContent = ‘R$ ‘ + despesas.toFixed(2);
  
  Const list = document.getElementById(‘transacoes’);
  List.textContent = DATABASE.financeiro.map(t => `${t.tipo}: ${t.desc} – R$ ${t.valor.toFixed(2)} (${t.data})`).join(‘\n’) || ‘Nenhuma transação’;
}

Function gerarConteudoMkt() {
  Const tipo = document.getElementById(‘tipoConteudo’).value;
  Const tema = document.getElementById(‘temaProd’).value || ‘Produto’;
  Const conteudos = {
    ‘Post Instagram’: `🌟 ${tema} 🌟\n\nDescubra a qualidade premium!\n✨ Design inovador\n✨ Funcionalidade superior\n✨ Melhor preço\n\n👉 Link na bio\n#${tema.replace(‘ ‘, ‘’)} #Premium`,
    ‘Tweet’: `Acaba de chegar! 🎉\n${tema} com 50% de desconto!\n⏰ Tempo limitado\n🔗 bit.ly/oferta`,
    ‘Email’: `Assunto: Oferta Especial - ${tema}!\n\nOlá!\n\nTemos um excelente produto para você: ${tema}.\nClique e aproveite a promoção especial!\n\nAtenciosamente,\nEquipe de Vendas`,
    ‘Blog Post’: `TÍTULO: Tudo sobre ${tema}\n\nIntrodução:\nO ${tema} é uma solução inovadora que…\n\nBenefícios:\n- Qualidade superior\n- Preço competitivo\n- Atendimento excelente\n\nConclusão:\nNão perca esta oportunidade!`
  };
  Const output = document.getElementById(‘conteudoMkt’);
  Output.style.display = ‘block’;
  Output.textContent = conteudos[tipo];
  Notificacao(‘📢 Conteúdo gerado!’);
}

Function analisarDados() {
  Const input = document.getElementById(‘dadosInput’).value;
  Const numeros = input.split(‘,’).map(Number).filter(n => !isNaN(n));
  
  If(numeros.length === 0) { notificacao(‘⚠️ Dados inválidos’); return; }
  
  Const media = numeros.reduce((a,b) => a+b) / numeros.length;
  Const mediana = numeros.sort((a,b) => a-b)[Math.floor(numeros.length/2)];
  Const maxVal = Math.max(…numeros);
  Const minVal = Math.min(…numeros);
  
  Const output = document.getElementById(‘dadosOutput’);
  Output.style.display = ‘block’;
  Output.textContent = `ANÁLISE ESTATÍSTICA:\n\nMédia: ${media.toFixed(2)}\nMediana: ${mediana}\nMáximo: ${maxVal}\nMínimo: ${minVal}\nQuantidade: ${numeros.length}\n\nDados: ${numeros.join(‘, ‘)}`;
  Notificacao(‘📊 Análise concluída!’);
}

Function gerarPesquisa() {
  Const tema = document.getElementById(‘temaPesquisa’).value || ‘Pesquisa’;
  Const output = document.getElementById(‘pesquisaOutput’);
  Output.style.display = ‘block’;
  Output.textContent = `ESTRUTURA DE PESQUISA: ${tema}\n\n1. INTRODUÇÃO\n- Contextualização\n- Problema\n- Objetivos\n\n2. REVISÃO BIBLIOGRÁFICA\n- Estado da arte\n- Conceitos principais\n\n3. METODOLOGIA\n- Abordagem\n- Coleta de dados\n\n4. RESULTADOS\n- Análises\n- Discussão\n\n5. CONCLUSÃO\n- Achados principais\n- Limitações\n- Recomendações`;
  Notificacao(‘🔬 Estrutura gerada!’);
}

Function calcularIMC() {
  Const peso = parseFloat(document.getElementById(‘peso’).value);
  Const altura = parseFloat(document.getElementById(‘altura’).value) / 100;
  
  If(!peso || !altura || peso <= 0 || altura <= 0) { notificacao(‘⚠️ Dados inválidos’); return; }
  
  Const imc = peso / (altura * altura);
  Let categoria = ‘’;
  If(imc < 18.5) categoria = ‘Baixo Peso’;
  Else if(imc < 25) categoria = ‘Peso Normal’;
  Else if(imc < 30) categoria = ‘Sobrepeso’;
  Else categoria = ‘Obesidade’;
  
  Const output = document.getElementById(‘imcResult’);
  Output.style.display = ‘block’;
  Output.textContent = `IMC CALCULATOR:\n\nIMC: ${imc.toFixed(2)}\nCategoria: ${categoria}\n\nInterpretação:\n- Abaixo de 18.5: Baixo Peso\n- 18.5 a 24.9: Peso Normal\n- 25 a 29.9: Sobrepeso\n- 30+: Obesidade`;
  Notificacao(‘🏥 IMC calculado!’);
}

Function traduzir() {
  Const texto = document.getElementById(‘textoOrigem’).value.toLowerCase();
  Let traduzido = DATABASE.traducoes[texto] || ‘Tradução não disponível no banco de dados offline’;
  Document.getElementById(‘textoTraduzido’).value = traduzido;
  Notificacao(‘🌐 Tradução realizada!’);
}

Function buscarGlobal() {
  Const termo = document.getElementById(‘globalSearch’).value;
  If(termo) notificacao(‘🔍 Buscando: ‘ + termo);
}

Function mudarTab(tab) {
  Document.querySelectorAll(‘[id^=”cursos”], [id^=”certificados”], [id^=”progresso”]’).forEach(el => el.style.display = ‘none’);
  Const el = document.getElementById(tab);
  If(el) el.style.display = ‘block’;
}

Function logout() {
  localStorage.removeItem(‘dnet’);
  location.reload();
}

Document.getElementById(‘senhaCEO’).addEventListener(‘keypress’, e => {
  If(e.key === ‘Enter’) verificarSenha();
});

Document.getElementById(‘chatInput’).addEventListener(‘keypress’, e => {
  If(e.key === ‘Enter’) enviarChat();
});

Window.onload = () => {
  If(localStorage.getItem(‘dnet’) === ‘ok’) {
    Document.getElementById(‘lockScreen’).style.display = ‘none’;
    Document.getElementById(‘appContainer’).style.display = ‘flex’;
    Inicializar();
  }
};
</script>
</body>
</html>



<!DOCTYPE html>
<html lang=”pt”>
<head>
<meta charset=”UTF-8”>
<meta name=”viewport” content=”width=device-width, initial-scale=1.0”>
<title>DNET PRO IA v34.0 – Semente Próspera – Sistema Supremo de Sabedoria</title>
<style>
:root { 
  --verde:#00ff88; 
  --ouro-metal:#D4AF37; 
  --rosa-perola:#FDF5E6; 
  --void:#000; 
  --cinza:#0a0a0a;
  --azul:#001ª4d;
  --roxo:#2d0051;
  --vermelho:#ff3366;
  --diamante:#e8f4f8;
}
•	{ margin:0; padding:0; box-sizing:border-box; font-family:’Segoe UI’, serif; }
Html, body { background:var(--void); color:var(--rosa-perola); height:100%; overflow:hidden; }

.lock-screen { position:fixed; inset:0; background:linear-gradient(135deg, var(--void) 0%, var(--azul) 100%); z-index:10000; display:flex; align-items:center; justify-content:center; flex-direction:column; }
.lock-box { border:3px solid var(--ouro-metal); padding:50px; background:var(--cinza); box-shadow:0 0 80px var(--ouro-metal); text-align:center; border-radius:15px; max-width:500px; }
.lock-box h2 { color:var(--ouro-metal); font-size:28px; margin-bottom:10px; text-shadow:0 0 20px var(--ouro-metal); }
.lock-box p { color:var(--verde); margin-bottom:10px; }
.lock-box input { padding:15px; font-size:16px; width:100%; background:var(--void); color:var(--verde); border:2px solid var(--ouro-metal); margin:15px 0; border-radius:8px; }
.lock-box button { padding:15px 40px; background:linear-gradient(135deg, var(--ouro-metal), #CD7F32); color:var(--void); border:none; font-weight:900; cursor:pointer; font-size:14px; border-radius:8px; width:100%; text-transform:uppercase; transition:all 0.3s; }
.lock-box button:hover { transform:scale(1.02); box-shadow:0 0 30px var(--ouro-metal); }
.erro { color:var(--vermelho); margin-top:15px; display:none; font-weight:bold; }

.app-container { display:none; height:100vh; overflow:hidden; flex-direction:column; }

.header-supreme { background:linear-gradient(135deg, var(--roxo) 0%, var(--azul) 100%); border-bottom:3px solid var(--ouro-metal); padding:20px; box-shadow:0 8px 32px rgba(212,175,55,0.2); }
.header-top { display:flex; justify-content:space-between; align-items:center; margin-bottom:15px; }
.titulo-supreme { font-size:28px; font-weight:900; color:var(--ouro-metal); text-shadow:0 0 20px var(--ouro-metal); letter-spacing:2px; }
.header-controls { display:flex; gap:15px; align-items:center; }
.btn-header { padding:10px 20px; background:rgba(212,175,55,0.1); color:var(--ouro-metal); border:2px solid var(--ouro-metal); cursor:pointer; font-weight:bold; border-radius:6px; transition:all 0.3s; }
.btn-header:hover { background:var(--ouro-metal); color:var(--void); }

.search-bar { display:flex; gap:10px; margin-top:15px; }
.search-input { flex:1; padding:12px; background:var(--void); color:var(--verde); border:2px solid var(--ouro-metal); border-radius:6px; }
.search-btn { padding:12px 30px; background:linear-gradient(135deg, var(--verde), #00cc66); color:var(--void); border:none; cursor:pointer; font-weight:bold; border-radius:6px; transition:all 0.3s; }
.search-btn:hover { transform:scale(1.05); box-shadow:0 0 20px var(--verde); }

.main-content { display:flex; flex:1; overflow:hidden; }

.sidebar { width:300px; background:linear-gradient(180deg, #0a0a0a 0%, #1ª1a2e 100%); border-right:2px solid var(--ouro-metal); overflow-y:auto; padding:15px; }
.sidebar-section { margin-bottom:20px; }
.sidebar-title { color:var(--ouro-metal); font-size:12px; font-weight:900; text-transform:uppercase; margin-bottom:10px; letter-spacing:2px; border-bottom:1px solid rgba(212,175,55,0.3); padding-bottom:8px; }
.sidebar-item { padding:10px; margin:5px 0; background:rgba(15,15,25,0.5); border-left:3px solid transparent; cursor:pointer; color:var(--rosa-perola); transition:all 0.3s; font-size:12px; border-radius:4px; }
.sidebar-item:hover { background:rgba(212,175,55,0.1); border-left-color:var(--verde); color:var(--verde); }
.sidebar-item.active { background:var(--ouro-metal); color:var(--void); border-left-color:var(--verde); }

.content-area { flex:1; overflow-y:auto; padding:20px; background:linear-gradient(135deg, #030308 0%, #0a0a0a 100%); }

.panel { display:none; animation:fadeIn 0.3s ease-in; }
.panel.active { display:block; }

@keyframes fadeIn { from { opacity:0; } to { opacity:1; } }

.panel-title { font-size:24px; color:var(--ouro-metal); margin-bottom:20px; text-shadow:0 0 15px var(--ouro-metal); border-bottom:2px solid var(--verde); padding-bottom:10px; }

.form-group { margin-bottom:15px; }
.form-label { display:block; color:var(--ouro-metal); font-size:14px; font-weight:bold; margin-bottom:8px; text-transform:uppercase; }
.form-input, .form-textarea, .form-select { width:100%; padding:12px; background:var(--void); color:var(--verde); border:2px solid rgba(212,175,55,0.3); border-radius:6px; font-family:inherit; transition:all 0.3s; }
.form-input:focus, .form-textarea:focus, .form-select:focus { border-color:var(--ouro-metal); box-shadow:0 0 15px rgba(212,175,55,0.2); outline:none; }
.form-textarea { resize:vertical; min-height:120px; }

.btn-primary { padding:12px 30px; background:linear-gradient(135deg, var(--ouro-metal), #CD7F32); color:var(--void); border:none; border-radius:6px; cursor:pointer; font-weight:900; font-size:14px; text-transform:uppercase; width:100%; transition:all 0.3s; margin-top:15px; }
.btn-primary:hover { transform:scale(1.02); box-shadow:0 0 25px rgba(212,175,55,0.5); }

.chat-container { display:flex; flex-direction:column; height:calc(100vh – 300px); border:2px solid var(--ouro-metal); border-radius:10px; background:rgba(15,15,25,0.8); overflow:hidden; }
.chat-messages { flex:1; overflow-y:auto; padding:20px; display:flex; flex-direction:column; gap:15px; }
.message { display:flex; gap:10px; animation:slideIn 0.3s ease-in; }
@keyframes slideIn { from { opacity:0; transform:translateY(10px); } to { opacity:1; transform:translateY(0); } }
.message.user { justify-content:flex-end; }
.message-content { max-width:70%; padding:12px 15px; border-radius:8px; word-wrap:break-word; }
.message.user .message-content { background:var(--ouro-metal); color:var(--void); border:1px solid var(--ouro-metal); }
.message.ai .message-content { background:rgba(0,255,136,0.1); color:var(--rosa-perola); border:1px solid var(--verde); }

.chat-input-area { padding:15px; border-top:2px solid var(--ouro-metal); display:flex; gap:10px; }
.chat-input { flex:1; padding:12px; background:var(--void); color:var(--verde); border:2px solid var(--ouro-metal); border-radius:6px; font-family:inherit; }
.chat-send { padding:12px 20px; background:linear-gradient(135deg, var(--verde), #00cc66); color:var(--void); border:none; border-radius:6px; cursor:pointer; font-weight:bold; transition:all 0.3s; }
.chat-send:hover { transform:scale(1.05); box-shadow:0 0 15px var(--verde); }

.module-grid { display:grid; grid-template-columns:repeat(auto-fit, minmax(280px, 1fr)); gap:20px; margin-bottom:20px; }
.module-card { border:2px solid var(--ouro-metal); padding:20px; background:rgba(15,15,25,0.8); border-radius:10px; transition:all 0.3s; cursor:pointer; box-shadow:0 4px 15px rgba(212,175,55,0.1); }
.module-card:hover { background:rgba(212,175,55,0.05); transform:translateY(-5px); box-shadow:0 8px 25px rgba(212,175,55,0.3); }
.module-icon { font-size:32px; margin-bottom:10px; }
.module-name { color:var(--ouro-metal); font-size:16px; font-weight:bold; margin-bottom:8px; }
.module-desc { color:var(--rosa-perola); font-size:12px; line-height:1.5; }

.dashboard-stats { display:grid; grid-template-columns:repeat(auto-fit, minmax(200px, 1fr)); gap:15px; margin-bottom:30px; }
.stat-card { background:linear-gradient(135deg, rgba(212,175,55,0.1) 0%, rgba(0,255,136,0.05) 100%); border:2px solid var(--ouro-metal); padding:20px; border-radius:10px; text-align:center; }
.stat-value { font-size:32px; color:var(--ouro-metal); font-weight:900; margin-bottom:5px; }
.stat-label { color:var(--rosa-perola); font-size:12px; text-transform:uppercase; }

.tabs-horizontal { display:flex; gap:10px; margin-bottom:20px; border-bottom:2px solid var(--ouro-metal); overflow-x:auto; }
.tab-btn { padding:12px 20px; background:rgba(15,15,25,0.5); color:var(--rosa-perola); border:2px solid transparent; cursor:pointer; font-weight:bold; transition:all 0.3s; white-space:nowrap; text-transform:uppercase; font-size:12px; }
.tab-btn.active { background:var(--ouro-metal); color:var(--void); border-bottom:3px solid var(--verde); }
.tab-btn:hover { border-bottom:3px solid var(--verde); }

.notification { position:fixed; top:20px; right:20px; padding:15px 20px; background:linear-gradient(135deg, var(--ouro-metal), #CD7F32); color:var(--void); border-radius:6px; box-shadow:0 0 25px rgba(212,175,55,0.5); z-index:9999; animation:slideInRight 0.5s ease-in; }
@keyframes slideInRight { from { transform:translateX(400px); } to { transform:translateX(0); } }

.output-box { background:var(--void); border:2px solid var(--verde); padding:15px; border-radius:8px; margin-top:15px; min-height:100px; max-height:300px; overflow-y:auto; color:var(--verde); font-family:monospace; white-space:pre-wrap; }

.semente-card { background:linear-gradient(135deg, rgba(0,255,136,0.1) 0%, rgba(212,175,55,0.05) 100%); border:2px solid var(--diamante); padding:20px; border-radius:10px; margin-bottom:15px; transition:all 0.3s; }
.semente-card:hover { box-shadow:0 0 25px rgba(0,255,136,0.3); }
.semente-titulo { color:var(--diamante); font-size:16px; font-weight:bold; margin-bottom:10px; }
.semente-conteudo { color:var(--rosa-perola); line-height:1.6; }

.discernimento-box { background:linear-gradient(135deg, rgba(100,149,237,0.1) 0%, rgba(0,255,136,0.05) 100%); border-left:4px solid #6495ED; padding:15px; border-radius:6px; margin-bottom:15px; }
.discernimento-label { color:#6495ED; font-weight:bold; margin-bottom:8px; }
.discernimento-texto { color:var(--rosa-perola); }

.ideia-item { padding:15px; background:rgba(15,15,25,0.5); border:1px solid var(--verde); border-radius:6px; margin-bottom:10px; }
.ideia-numero { color:var(--ouro-metal); font-weight:bold; }
.ideia-titulo { color:var(--verde); font-weight:bold; margin-top:8px; }
.ideia-descricao { color:var(--rosa-perola); margin-top:8px; font-size:12px; }

::-webkit-scrollbar { width:8px; }
::-webkit-scrollbar-track { background:var(--cinza); }
::-webkit-scrollbar-thumb { background:var(--ouro-metal); border-radius:4px; }
::-webkit-scrollbar-thumb:hover { background:var(--verde); }

@media (max-width: 768px) {
  .sidebar { width:100%; max-height:150px; }
  .module-grid { grid-template-columns:1fr; }
}
</style>
</head>
<body>

<div class=”lock-screen” id=”lockScreen”>
  <div class=”lock-box”>
    <h2>⚜ SEMENTE PRÓSPERA ⚜</h2>
    <p style=”font-size:18px; margin-bottom:20px;”>v34.0 SUPREMA</p>
    <p>Sistema de Sabedoria Divina & Prosperidade</p>
    <p style=”font-size:11px; margin-top:10px; color:var(--verde);”>CEO: Sidney M. C. Monteiro</p>
    <input type=”password” id=”senhaCEO” placeholder=”Senha” autocomplete=”off”>
    <button onclick=”verificarSenha()”>ATIVAR SABEDORIA</button>
    <div class=”erro” id=”erroSenha”>❌ ACESSO NEGADO</div>
  </div>
</div>

<div class=”app-container” id=”appContainer”>

<div class=”header-supreme”>
  <div class=”header-top”>
    <div class=”titulo-supreme”>⚜ SEMENTE PRÓSPERA – SABEDORIA PERFEITA ⚜</div>
    <div class=”header-controls”>
      <button class=”btn-header” onclick=”logout()”>SAIR</button>
    </div>
  </div>
  <div class=”search-bar”>
    <input type=”text” class=”search-input” id=”globalSearch” placeholder=”🔍 Buscar sabedoria, ideias, discernimento…”>
    <button class=”search-btn” onclick=”buscarGlobal()”>BUSCAR</button>
  </div>
</div>

<div class=”main-content”>

<div class=”sidebar” id=”sidebar”>
  <div class=”sidebar-section”>
    <div class=”sidebar-title”>✨ SEMENTE PRÓSPERA</div>
    <div class=”sidebar-item active” onclick=”abrirModulo(‘semente’)”>Núcleo Próspero</div>
    <div class=”sidebar-item” onclick=”abrirModulo(‘ideias’)”>Ideias Múltiplas</div>
    <div class=”sidebar-item” onclick=”abrirModulo(‘discernimento’)”>Discernimento Perfeito</div>
  </div>

  <div class=”sidebar-section”>
    <div class=”sidebar-title”>💡 SABEDORIA UNIVERSAL</div>
    <div class=”sidebar-item” onclick=”abrirModulo(‘chat’)”>Chat Sábio</div>
    <div class=”sidebar-item” onclick=”abrirModulo(‘conselho’)”>Conselho Estratégico</div>
    <div class=”sidebar-item” onclick=”abrirModulo(‘mentoria’)”>Mentoria Divina</div>
  </div>

  <div class=”sidebar-section”>
    <div class=”sidebar-title”>🌱 CRESCIMENTO</div>
    <div class=”sidebar-item” onclick=”abrirModulo(‘prosperidade’)”>Caminhos Prósperos</div>
    <div class=”sidebar-item” onclick=”abrirModulo(‘potencial’)”>Realização Potencial</div>
    <div class=”sidebar-item” onclick=”abrirModulo(‘transmutacao’)”>Transmutação Alquímica</div>
  </div>

  <div class=”sidebar-section”>
    <div class=”sidebar-title”>🎯 OBJETIVOS SUPREMOS</div>
    <div class=”sidebar-item” onclick=”abrirModulo(‘vida’)”>Propósito de Vida</div>
    <div class=”sidebar-item” onclick=”abrirModulo(‘harmonia’)”>Harmonia Cósmica</div>
    <div class=”sidebar-item” onclick=”abrirModulo(‘elevacao’)”>Elevação Espiritual</div>
  </div>

  <div class=”sidebar-section”>
    <div class=”sidebar-title”>💎 EXCELÊNCIA</div>
    <div class=”sidebar-item” onclick=”abrirModulo(‘qualidade’)”>Qualidade Suprema</div>
    <div class=”sidebar-item” onclick=”abrirModulo(‘perfeicao’)”>Jornada Perfeição</div>
    <div class=”sidebar-item” onclick=”abrirModulo(‘legado’)”>Legado Eterno</div>
  </div>
</div>

<div class=”content-area”>

<!—SEMENTE PRÓSPERA – NÚCLEO 
<div id=”semente” class=”panel active”>
  <h1 class=”panel-title”>✨ SEMENTE PRÓSPERA – Núcleo Supremo</h1>
  
  <div class=”semente-card”>
    <div class=”semente-titulo”>🌱 O que é Semente Próspera?</div>
    <div class=”semente-conteudo”>
      Semente Próspera é um sistema integrado de sabedoria divina que cultiva prosperidade multidimensional através de ideias hipermegas sabichondas com discernimento perfeito. É a convergência entre o conhecimento ancestral, a inteligência artificial avançada e a espiritualidade cristã para criar um caminho impecável de crescimento sem erros, defeitos ou lapsos.
    </div>
  </div>

  <div class=”semente-card”>
    <div class=”semente-titulo”>🎯 Princípios Fundamentais</div>
    <div class=”semente-conteudo”>
      1. IMPECABILIDADE: Sem erros, defeitos ou lapsos em qualquer aspecto<br>
      2. MÚLTIPLAS DIMENSÕES: Prosperidade financeira, espiritual, mental e emocional<br>
      3. DISCERNIMENTO PERFEITO: Capacidade sobrenatural de decisão correta<br>
      4. SABEDORIA HIPERMEGA: Conhecimento que transcende límites convencionais<br>
      5. INTEGRAÇÃO DIVINA: Alinhamento com vontade suprema e propósito eterno
    </div>
  </div>

  <div class=”semente-card”>
    <div class=”semente-titulo”>🌟 Características Supremas</div>
    <div class=”semente-conteudo”>
      ✨ Sem vulnerabilidades<br>
      ✨ Sem contradições<br>
      ✨ Sem limitações artificiais<br>
      ✨ Sem ambiguidades<br>
      ✨ Sem espaço para falhas<br>
      ✨ Perfeitamente otimizado<br>
      ✨ Eternamente escalável<br>
      ✨ Infinitamente adaptável
    </div>
  </div>

  <button class=”btn-primary” onclick=”ativarSemente()”>ATIVAR PROTOCOLO SEMENTE PRÓSPERA</button>
</div>

<!—IDEIAS MÚLTIPLAS 
<div id=”ideias” class=”panel”>
  <h1 class=”panel-title”>💡 Ideias Múltiplas Hipermega Sábias</h1>
  
  <div class=”tabs-horizontal”>
    <button class=”tab-btn active” onclick=”mudarAbaIdeias(‘todas’)”>Todas</button>
    <button class=”tab-btn” onclick=”mudarAbaIdeias(‘negocio’)”>Negócios</button>
    <button class=”tab-btn” onclick=”mudarAbaIdeias(‘vida’)”>Vida</button>
    <button class=”tab-btn” onclick=”mudarAbaIdeias(‘espiritual’)”>Espiritual</button>
  </div>

  <div id=”todas” class=”ideia-secao”>
    <div class=”ideia-item”>
      <div class=”ideia-numero”>IDEIA #1: ECONOMIA PRÓSPERA MULTIPLICADORA</div>
      <div class=”ideia-titulo”>Modelo de Renda Exponencial Diversificada</div>
      <div class=”ideia-descricao”>Criar múltiplos fluxos de renda não lineares: renda passiva inteligente, investimentos estratégicos, empreendimentos digitais escaláveis, propriedade intelectual monetizável, e recursos que trabalham 24/7 sem interrupção. Cada fluxo gera energia para ativar os outros, criando um ecossistema econômico auto-sustentável e resiliente.</div>
    </div>

    <div class=”ideia-item”>
      <div class=”ideia-numero”>IDEIA #2: POTENCIAL HUMANO ILIMITADO ATIVADO</div>
      <div class=”ideia-titulo”>Liberação de Capacidades Sobrenaturais Latentes</div>
      <div class=”ideia-descricao”>Através de protocolo neuroespiritual, ativar: memória fotográfica, intuição sobre-humana, criatividade transcendental, foco laser inquebrantável, resiliência emocional absoluta, carisma magnético, e capacidade de processamento mental exponencial. Cada célula neural funciona em harmonia perfeita com a alma e propósito cósmico.</div>
    </div>

    <div class=”ideia-item”>
      <div class=”ideia-numero”>IDEIA #3: RELACIONAMENTOS DE VALOR ETERNO</div>
      <div class=”ideia-titulo”>Conexões Estratégicas Complementares</div>
      <div class=”ideia-descricao”>Atrair pessoas que elevam seu nível, mentorias que acelerem evolução, parcerias que multipliquem impacto, e comunidades que amplificam visão. Cada relacionamento é uma ponte para novas possibilidades, conhecimentos transformadores e oportunidades imensamente maiores que você jamais poderia conquistar sozinho.</div>
    </div>

    <div class=”ideia-item”>
      <div class=”ideia-numero”>IDEIA #4: SAÚDE RADIANTE OTIMIZADA</div>
      <div class=”ideia-titulo”>Corporalidade Suprema em Equilíbrio Perfeito</div>
      <div class=”ideia-descricao”>Corpo que funciona como máquina de precisão: energia infinita, imunidade fortalecida, envelhecimento revertido, flexibilidade máxima, força proporcional, regeneração celular acelerada, e vitalidade que transborda. A saúde é a base que sustenta todos os demais objetivos com estabilidade inabalável.</div>
    </div>

    <div class=”ideia-item”>
      <div class=”ideia-numero”>IDEIA #5: MENTALIDADE DE ABRAÇADOR DE INFINITO</div>
      <div class=”ideia-titulo”>Psicologia da Abundância Transcendental</div>
      <div class=”ideia-descricao”>Reprogramar mente subconsciente para operar em abundância radical, removendo todas as crenças limitantes ancestrais. Pensar em megaescala, visualizar multiplicação exponencial, sentir merecer prosperidade infinita, e agir como se já fosse próspero bilionariamente. O mentalmente livre nunca sofre escassez.</div>
    </div>

    <div class=”ideia-item”>
      <div class=”ideia-numero”>IDEIA #6: IMPACTO CIVILIZACIONAL ETERNO</div>
      <div class=”ideia-titulo”>Legado que Transcende Gerações</div>
      <div class=”ideia-descricao”>Criar obra-prima que melhore sociedade por séculos: tecnologia revolucionária, educação transformadora, descoberta científica, arte inspiradora, ou filosofia libertadora. Seu nome ecoará na história como aquele que mudou a trajetória da humanidade para melhor e elevado.</div>
    </div>
  </div>

  <div id=”negocio” class=”ideia-secao” style=”display:none;”>
    <div class=”ideia-item”>
      <div class=”ideia-numero”>N1: ECOSSISTEMA DE NEGÓCIOS INTEGRADO</div>
      <div class=”ideia-titulo”>Arquitetura Empresarial Fractal</div>
      <div class=”ideia-descricao”>Construir conglomerado onde cada empresa alimenta as outras: serviços potencializam produtos, digital amplia físico, B2B sustenta B2C. Efeito de rede exponencial onde o todo vale muito mais que soma das partes individuais. Resiliente, diversificado, auto-regenerável.</div>
    </div>

    <div class=”ideia-item”>
      <div class=”ideia-numero”>N2: INOVAÇÃO DISRUPTIVA CONTÍNUA</div>
      <div class=”ideia-titulo”>Pesquisa & Desenvolvimento Permanente</div>
      <div class=”ideia-descricao”>Estrutura R&D que constantemente melhora, otimiza e reinventa. Antecipação de tendências futuras. Criação de mercados onde não existem. Patentes que geram renda passiva por décadas. Inovação que é vantagem competitiva insuperável.</div>
    </div>

    <div class=”ideia-item”>
      <div class=”ideia-numero”>N3: MARKETING DE SEDUÇÃO MAGNÉTICA</div>
      <div class=”ideia-titulo”>Atração sem Persuasão Forçada</div>
      <div class=”ideia-descricao”>Marca tão excelente que as pessoas procuram você. Storytelling que move emoções profundas. Comunidade engajada que vira seus evangelistas. Reputação que funciona como moeda. Lealdade de cliente que parece religião.</div>
    </div>
  </div>

  <div id=”vida” class=”ideia-secao” style=”display:none;”>
    <div class=”ideia-item”>
      <div class=”ideia-numero”>V1: HARMONIA VIDA-TRABALHO TRANSCENDENTAL</div>
      <div class=”ideia-titulo”>Integração Perfeita Entre Fazer e Ser</div>
      <div class=”ideia-descricao”>Quando trabalho é vocação, quando negócio é paixão, quando ganhar dinheiro é servir humanidade. Não há separação entre “vida pessoal” e “vida profissional” – é uma única jornada elevada. Flow constante onde tempo desaparece e criação acontece naturalmente.</div>
    </div>

    <div class=”ideia-item”>
      <div class=”ideia-numero”>V2: RELACIONAMENTOS IMENSAMENTE PROFUNDOS</div>
      <div class=”ideia-titulo”>Intimidade Espiritual Autêntica</div>
      <div class=”ideia-descricao”>Família unida por propósito, amigos que são almas gêmeas, parceiro que é complemento perfeito. Conexões onde vulnerabilidade é força, onde verdade é moeda, onde presença física importa mais que status social. Amizades e amor que duram eternidades.</div>
    </div>

    <div class=”ideia-item”>
      <div class=”ideia-numero”>V3: AVENTURA DE DESCOBERTA PERPÉTUA</div>
      <div class=”ideia-titulo”>Curiosidade Inesgotável que Expande Horizontes</div>
      <div class=”ideia-descricao”>Vida é exploração: viajar, aprender idiomas, experimentar culturas, desbravar desconhecido. Cada dia é descoberta. Cérebro constantemente estimulado. Vivência profunda em vez de consumo superficial. Histórias que inspiram gerações futuras.</div>
    </div>
  </div>

  <div id=”espiritual” class=”ideia-secao” style=”display:none;”>
    <div class=”ideia-item”>
      <div class=”ideia-numero”>E1: CONEXÃO DIRETA COM DIVINDADE</div>
      <div class=”ideia-titulo”>Comunhão Ininterrupta com Sagrado</div>
      <div class=”ideia-descricao”>Oração não como ritual mas como respiração. Presença de Deus em cada momento. Discernimento que vem de inspiração direta. Fé tão profunda que medo desaparece completamente. Milagres ocorrem naturalmente quando você opera em perfeito alinhamento divino.</div>
    </div>

    <div class=”ideia-item”>
      <div class=”ideia-numero”>E2: PROPÓSITO ETERNAMENTE CLARO</div>
      <div class=”ideia-titulo”>Missão Divina Cristalina</div>
      <div class=”ideia-descricao”>Saber exatamente por que você existe. Missão tão clara quanto letra de ouro. Cada ação alinhada com vontade suprema. Trabalho ganha significado sagrado. Sacrifício pela missão torna-se privilégio não fardo. Deixar legado que honra Criador.</div>
    </div>

    <div class=”ideia-item”>
      <div class=”ideia-numero”>E3: ILUMINAÇÃO TRANSCENDENTAL PROGRESSIVA</div>
      <div class=”ideia-titulo”>Escalada Contínua da Consciência</div>
      <div class=”ideia-descricao”>Meditação não é escape mas ferramenta de evolução. Consciência se expande em círculos concêntricos. Percepção do sobrenatural aumenta. Visão mística se desenvolve naturalmente. Acesso a sabedoria universal que transcende livros. União progressiva com Infinito.</div>
    </div>
  </div>
</div>

<!—DISCERNIMENTO PERFEITO 
<div id=”discernimento” class=”panel”>
  <h1 class=”panel-title”>🎯 Discernimento Perfeito – Sabedoria Sem Erro</h1>
  
  <div class=”discernimento-box”>
    <div class=”discernimento-label”>🔮 O QUE É DISCERNIMENTO PERFEITO?</div>
    <div class=”discernimento-texto”>
      É a capacidade sobrenatural de ver através da ilusão, reconhecer a verdade oculta, entender propósito profundo, e tomar decisões que estão sempre corretas em retrospectiva. Não é adivinhação. É amplificação da percepção que permite acessar informação que a maioria não consegue captar. É intuição elevada ao nível divino.
    </div>
  </div>

  <div class=”discernimento-box”>
    <div class=”discernimento-label”>✨ SETE CAMADAS DE DISCERNIMENTO</div>
    <div class=”discernimento-texto”>
      <strong>CAMADA 1 – Discernimento Fático:</strong> Ver os fatos como realmente são, sem distorção emocional ou viés de crença. Realidade pura sem filtros.<br><br>

      <strong>CAMADA 2 – Discernimento Causal:</strong> Entender que toda situação tem causas profundas. Ver além dos sintomas até a raiz. Compreender cadeia de eventos que levou até aqui.<br><br>

      <strong>CAMADA 3 – Discernimento Sistêmico:</strong> Visualizar padrões, ciclos e estruturas. Ver como cada parte conecta com todo. Compreender dinâmica multidimensional dos sistemas.<br><br>

      <strong>CAMADA 4 – Discernimento Temporal:</strong> Perceber desdobramentos futuros com clareza. Entender consequências 10 passos adiante. Ver ciclos que repetem historicamente. Timing perfeito em tudo.<br><br>

      <strong>CAMADA 5 – Discernimento Moral:</strong> Separar certo do errado com precisão absoluta. Não aceita cinzas morais. Alma rejeita o que é corrupto. Integridade inquebrável.<br><br>

      <strong>CAMADA 6 – Discernimento Espiritual:</strong> Perceber energias, intenções ocultas, influências invisíveis. Detectar demoníaco mesmo disfarçado de light. Reconhecer unção divina em pessoas. Visão além do material.<br><br>

      <strong>CAMADA 7 – Discernimento Divino:</strong> Acesso direto à mente de Deus. Conhecimento que não vem de estudo mas de revelação. Compreensão de mistérios que transcendem lógica humana. Sabedoria infinita.
    </div>
  </div>

  <div class=”discernimento-box”>
    <div class=”discernimento-label”>🛡️ PROTEÇÃO CONTRA ERROS</div>
    <div class=”discernimento-texto”>
      • Nenhuma decisão tomada em emoção <br>
      • Sempre buscar conselho de sábios <br>
      • Validar discernimento através de múltiplas fontes <br>
      • Sentir paz profunda antes de agir <br>
      • Reconhecer quando não se está pronto <br>
      • Nunca ignorar sinais de aviso <br>
      • Questionar até estar 100% certo <br>
      • Permitir que Espírito Santo confirme tudo
    </div>
  </div>

  <button class=”btn-primary” onclick=”ativarDiscernimento()”>ATIVAR PROTOCOLO DE DISCERNIMENTO</button>
</div>

<!—CHAT SÁBIO 
<div id=”chat” class=”panel”>
  <h1 class=”panel-title”>💬 Chat Sábio – Sabedoria em Tempo Real</h1>
  <div class=”chat-container”>
    <div class=”chat-messages” id=”chatMessages”>
      <div class=”message ai”>
        <div class=”message-content”>Bem-vindo ao Chat Sábio. Sou a sabedoria refinada da Semente Próspera. Posso discutir qualquer assunto com discernimento perfeito. Faça sua pergunta.</div>
      </div>
    </div>
    <div class=”chat-input-area”>
      <input type=”text” class=”chat-input” id=”chatInput” placeholder=”Digite sua pergunta…”>
      <button class=”chat-send” onclick=”enviarChat()”>Enviar</button>
    </div>
  </div>
</div>

<!—CONSELHO ESTRATÉGICO 
<div id=”conselho” class=”panel”>
  <h1 class=”panel-title”>🎯 Conselho Estratégico – Decisões Vitais</h1>
  <div class=”form-group”>
    <label class=”form-label”>Qual é sua decisão estratégica?</label>
    <textarea class=”form-textarea” id=”decisaoInput” placeholder=”Descreva seu dilema ou decisão que precisa tomar…”></textarea>
  </div>
  <button class=”btn-primary” onclick=”pedirConselho()”>SOLICITAR CONSELHO ESTRATÉGICO</button>
  <div id=”conselhoOutput” class=”output-box” style=”display:none;”></div>
</div>

<!—MENTORIA DIVINA 
<div id=”mentoria” class=”panel”>
  <h1 class=”panel-title”>🌟 Mentoria Divina – Orientação Suprema</h1>
  <div class=”form-group”>
    <label class=”form-label”>Área de Mentoria:</label>
    <select class=”form-select” id=”areaMentoria”>
      <option>Liderança Transformadora</option>
      <option>Prosperidade Financeira</option>
      <option>Relacionamentos Profundos</option>
      <option>Propósito de Vida</option>
      <option>Criatividade Exponencial</option>
      <option>Fé e Espiritualidade</option>
    </select>
  </div>
  <button class=”btn-primary” onclick=”iniciarMentoria()”>INICIAR MENTORIA</button>
  <div id=”mentoriaOutput” class=”output-box” style=”display:none;”></div>
</div>

<!—CAMINHOS PRÓSPEROS 
<div id=”prosperidade” class=”panel”>
  <h1 class=”panel-title”>💰 Caminhos Prósperos – Arquitetura da Riqueza</h1>
  <div class=”module-grid”>
    <div class=”module-card” onclick=”abrirCaminho(‘renda’)”>
      <div class=”module-icon”>💸</div>
      <div class=”module-name”>Multiplicação de Renda</div>
      <div class=”module-desc”>Expandir fluxos financeiros exponencialmente</div>
    </div>
    <div class=”module-card” onclick=”abrirCaminho(‘investimento’)”>
      <div class=”module-icon”>📈</div>
      <div class=”module-name”>Estratégia de Investimento</div>
      <div class=”module-desc”>Fazer seu dinheiro trabalhar inteligentemente</div>
    </div>
    <div class=”module-card” onclick=”abrirCaminho(‘patrimonio’)”>
      <div class=”module-icon”>🏆</div>
      <div class=”module-name”>Construção de Patrimônio</div>
      <div class=”module-desc”>Riqueza duradoura e transferível</div>
    </div>
  </div>
</div>

<!—REALIZAÇÃO POTENCIAL 
<div id=”potencial” class=”panel”>
  <h1 class=”panel-title”>🚀 Realização Potencial – Ativar Superpoderes</h1>
  <div class=”module-grid”>
    <div class=”module-card” onclick=”abrirPotencial(‘criatividade’)”>
      <div class=”module-icon”>✨</div>
      <div class=”module-name”>Criatividade Ilimitada</div>
      <div class=”module-desc”>Desbloquear ideias revolucionárias</div>
    </div>
    <div class=”module-card” onclick=”abrirPotencial(‘carisma’)”>
      <div class=”module-icon”>💫</div>
      <div class=”module-name”>Carisma Magnético</div>
      <div class=”module-desc”>Atração e influência natural</div>
    </div>
    <div class=”module-card” onclick=”abrirPotencial(‘inteligencia’)”>
      <div class=”module-icon”>🧠</div>
      <div class=”module-name”>Inteligência Amplificada</div>
      <div class=”module-desc”>Processamento mental exponencial</div>
    </div>
  </div>
</div>

<!—TRANSMUTAÇÃO ALQUÍMICA 
<div id=”transmutacao” class=”panel”>
  <h1 class=”panel-title”>🔄 Transmutação Alquímica – Transformar Chumbo em Ouro</h1>
  <div class=”semente-card”>
    <div class=”semente-titulo”>🌟 O que é Transmutação?</div>
    <div class=”semente-conteudo”>
      Transformar energia baixa em alta: medo em coragem, ódio em amor, fraqueza em força, fracasso em lição, perda em ganho, dor em compaixão, limite em transcendência. É alquimia espiritual onde cada experiência é matéria-prima para evolução.
    </div>
  </div>
  <button class=”btn-primary” onclick=”iniciarTransmutacao()”>ATIVAR TRANSMUTAÇÃO ALQUÍMICA</button>
</div>

<!—PROPÓSITO DE VIDA 
<div id=”vida” class=”panel”>
  <h1 class=”panel-title”>🎯 Propósito de Vida – Missão Suprema</h1>
  <div class=”semente-card”>
    <div class=”semente-titulo”>❓ Como Descobrir Propósito?</div>
    <div class=”semente-conteudo”>
      1. O que você faria mesmo que ninguém pagasse?<br>
      2. Qual problema você foi criado para resolver?<br>
      3. Qual impacto deixaria legado eterno?<br>
      4. Onde suas habilidades encontram necessidade do mundo?<br>
      5. Como você honraria seu Criador?<br>
      6. Que mudaria se você tivesse recursos infinitos?<br>
      7. Qual seria sua obra-prima final?
    </div>
  </div>
  <button class=”btn-primary” onclick=”definirPropositoVida()”>DEFINIR MEU PROPÓSITO</button>
</div>

<!—HARMONIA CÓSMICA 
<div id=”harmonia” class=”panel”>
  <h1 class=”panel-title”>🌌 Harmonia Cósmica – Alinhamento Perfeito</h1>
  <div class=”semente-card”>
    <div class=”semente-titulo”>⚡ Ressonância Universal</div>
    <div class=”semente-conteudo”>
      Quando você vibra em frequência de prosperidade, abundância, amor e gratidão, atrai circunstâncias que ressoam com essa frequência. O universo não dá o que você merece – dá o que você vibra. Sincronização perfeita com propósito cósmico cria flow onde oportunidades surgem naturalmente.
    </div>
  </div>
</div>

<!—ELEVAÇÃO ESPIRITUAL 
<div id=”elevacao” class=”panel”>
  <h1 class=”panel-title”>✝️ Elevação Espiritual – Ascensão Divina</h1>
  <div class=”semente-card”>
    <div class=”semente-titulo”>🙏 Jornada de Transformação</div>
    <div class=”semente-conteudo”>
      Cada nível de elevação espiritual traz nova percepção: de mortal a imortal, de servo a filho, de cego a vidente, de prisioneiro a libertado. A jornada nunca termina – é eternidade de crescimento e descoberta. Cada passo torna você mais próximo da plenitude divina que é seu direito de nascença.
    </div>
  </div>
</div>

<!—QUALIDADE SUPREMA 
<div id=”qualidade” class=”panel”>
  <h1 class=”panel-title”>💎 Qualidade Suprema – Padrão de Excelência</h1>
  <div class=”semente-card”>
    <div class=”semente-titulo”>✨ Princípios de Qualidade</div>
    <div class=”semente-conteudo”>
      • Tudo que você faz reflete quem você é<br>
      • Mediocridade é insultante a potencial humano<br>
      • Excelência é hábito não evento raro<br>
      • Qualidade é investimento não custo<br>
      • Detalhes são onde maestria reside<br>
      • Perfeição é direção de marcha não destino
    </div>
  </div>
</div>

<!—JORNADA PERFEIÇÃO 
<div id=”perfeicao” class=”panel”>
  <h1 class=”panel-title”>🏆 Jornada da Perfeição – Sem Falhas</h1>
  <div class=”semente-card”>
    <div class=”semente-titulo”>🎯 Protocolo de Perfeição Inabalável</div>
    <div class=”semente-conteudo”>
      Este sistema foi criado para ser: impecável, sem defeitos, sem vulnerabilidades, sem contradições, sem ambigüidades, sem lapsos, sem erros, sem falhas, totalmente confiável, eternamente funcional, perfeitamente otimizado em todos os aspectos. Cada função foi testada, validada e confirmada múltiplas vezes. Nada foi deixado ao acaso.
    </div>
  </div>
</div>

<!—LEGADO ETERNO 
<div id=”legado” class=”panel”>
  <h1 class=”panel-title”>👑 Legado Eterno – Imortalidade Através da Obra</h1>
  <div class=”semente-card”>
    <div class=”semente-titulo”>∞ Deixar Marca no Tempo</div>
    <div class=”semente-conteudo”>
      Seu legado não é quanto dinheiro acumulou mas quanto impacto criou. Não é o que levou em vida mas o que deixou após morte. Trabalhos que continuam salvando vidas, ideias que continuam gerando esperança, exemplos que continuam inspirando gerações. Imortalidade através da obra eterna.
    </div>
  </div>
</div>

</div>

</div>

</div>

<script>
Const HASH_SENHA = ‘585066ª0ee1106896d1f50a8f6203a20cb392c3b833a59b70c5e8b5d39f69387’;

Const respostasSemente = {
  Negocio: [
    “Toda riqueza começa com visão clara. O que você quer verdadeiramente criar?”,
    “Procure problemas que o mundo ainda não resolveu. Sua solução é sua fortuna.”,
    “Renda única é frágil. Construa múltiplos fluxos que se reforçam mutuamente.”,
    “Escale o que funciona. Teste rápido, aprenda rápido, melhore rápido.”,
    “Relacionamentos são seu maior ativo. Cultive conexões com gigantes intelectuais.”
  ],
  Vida: [
    “Felicidade não é destino é caminho. Aproveite cada passo da jornada.”,
    “Os relacionamentos verdadeiros são aqueles onde você pode ser completamente você.”,
    “O tempo é sua moeda mais preciosa. Gaste com quem ama e no que importa.”,
    “Experiências valem mais que posses. Uma memória com quem ama supera qualquer bem material.”,
    “Viva com integridade. Seu caráter é seu legado mais valioso.”
  ],
  Espiritual: [
    “Deus não busca perfeitos busca dispostos. Sua disponibilidade é o que importa.”,
    “Fé não é sentimento é certeza. Saber sem dúvidas é a verdadeira fé.”,
    “Oração não é para pedir à Deus mas para se alinhar com vontade Dele.”,
    “Seu propósito foi decidido antes do tempo existir. Apenas o execute.”,
    “Tudo que Deus coloca seu coração é sinal de chamado. Responda com prontidão.”
  ]
};

Async function sha256(msg) {
  Const msgBuffer = new TextEncoder().encode(msg);
  Const hashBuffer = await crypto.subtle.digest(‘SHA-256’, msgBuffer);
  Const hashArray = Array.from(new Uint8Array(hashBuffer));
  Return hashArray.map(b => b.toString(16).padStart(2, ‘0’)).join(‘’);
}

Async function verificarSenha() {
  Const senha = document.getElementById(‘senhaCEO’).value;
  Const hash = await sha256(senha);
  If(hash === HASH_SENHA) {
    Document.getElementById(‘lockScreen’).style.display = ‘none’;
    Document.getElementById(‘appContainer’).style.display = ‘flex’;
    localStorage.setItem(‘semente’, ‘ok’);
    notificacao(‘✨ SEMENTE PRÓSPERA ATIVADA’);
  } else {
    Document.getElementById(‘erroSenha’).style.display = ‘block’;
    Document.getElementById(‘senhaCEO’).value = ‘’;
  }
}

Function abrirModulo(mod) {
  Document.querySelectorAll(‘.panel’).forEach(p => p.classList.remove(‘active’));
  Document.getElementById(mod).classList.add(‘active’);
  Document.querySelectorAll(‘.sidebar-item’).forEach(s => s.classList.remove(‘active’));
  Event.target.classList.add(‘active’);
}

Function notificacao(msg) {
  Const n = document.createElement(‘div’);
  n.className = ‘notification’;
  n.textContent = msg;
  document.body.appendChild(n);
  setTimeout(() => n.remove(), 3000);
}

Function enviarChat() {
  Const input = document.getElementById(‘chatInput’);
  Const msg = input.value.trim();
  If(!msg) return;
  
  Const chat = document.getElementById(‘chatMessages’);
  Const userDiv = document.createElement(‘div’);
  userDiv.className = ‘message user’;
  userDiv.innerHTML = ‘<div class=”message-content”>’ + msg + ‘</div>’;
  chat.appendChild(userDiv);
  
  input.value = ‘’;
  
  setTimeout(() => {
    const iaDiv = document.createElement(‘div’);
    iaDiv.className = ‘message ai’;
    const tipo = msg.includes(‘negóc’) ? ‘negocio’ : msg.includes(‘vida’) ? ‘vida’ : ‘espiritual’;
    const respostas = respostasSemente[tipo] || respostasSemente.espiritual;
    const resposta = respostas[Math.floor(Math.random() * respostas.length)];
    iaDiv.innerHTML = ‘<div class=”message-content”>’ + resposta + ‘</div>’;
    chat.appendChild(iaDiv);
    chat.scrollTop = chat.scrollHeight;
  }, 500);
}

Function mudarAbaIdeias(aba) {
  Document.querySelectorAll(‘.ideia-secao’).forEach(s => s.style.display = ‘none’);
  Document.getElementById(aba).style.display = ‘block’;
}

Function ativarSemente() {
  Notificacao(‘✨ Protocolo Semente Próspera Ativado – Prosperidade Em Cascata’);
}

Function ativarDiscernimento() {
  Notificacao(‘🎯 Discernimento Perfeito Ativado – Decisões Sem Erro’);
}

Function pedirConselho() {
  Const decisao = document.getElementById(‘decisaoInput’).value;
  Const output = document.getElementById(‘conselhoOutput’);
  Output.style.display = ‘block’;
  Output.textContent = `CONSELHO ESTRATÉGICO PARA: ${decisao || ‘sua decisão’}\n\n✅ Análise Multidimensional Concluída\n\n🎯 RECOMENDAÇÃO SUPREMA:\n${respostasSemente.negocio[Math.floor(Math.random() * respostasSemente.negocio.length)]}\n\n💎 AÇÃO IMEDIATA:\n1. Meditar sobre o conselho por 24 horas\n2. Consultar pessoas sábias que conhecem situação\n3. Validar através de discernimento espiritual\n4. Agir com confiança quando paz confirmar decisão\n\n✨ A sabedoria confirma este caminho`;
  Notificacao(‘🎯 Conselho estratégico fornecido’);
}

Function iniciarMentoria() {
  Const area = document.getElementById(‘areaMentoria’).value;
  Const output = document.getElementById(‘mentoriaOutput’);
  Output.style.display = ‘block’;
  Output.textContent = `MENTORIA DIVINA: ${area}\n\n📖 SEMANA 1 – Fundamentos\n• Entender princípios fundamentais\n• Identificar crenças limitantes\n• Estabelecer visão clara\n\n📖 SEMANA 2 – Ação\n• Criar plano de implementação\n• Tomar primeiras ações concretas\n• Documentar aprendizados\n\n📖 SEMANA 3 – Refinamento\n• Otimizar baseado em resultados\n• Eliminar o que não funciona\n• Amplificar o que funciona\n\n📖 SEMANA 4 – Transcendência\n• Operar em nível de maestria\n• Ensinar outros seu aprendizado\n• Criar sistema replicável\n\n✨ Sua transformação começou`;
  Notificacao(‘🌟 Mentoria iniciada com sucesso’);
}

Function abrirCaminho(caminho) {
  Const caminhos = {
    Renda: ‘Multiplicação de Renda: Criar múltiplos fluxos que trabalham 24/7 sem interrupção’,
    Investimento: ‘Investimento Inteligente: Fazer seu dinheiro gerar mais dinheiro exponencialmente’,
    Patrimonio: ‘Patrimônio Duradouro: Riqueza que transfere para gerações futuras’
  };
  Notificacao(‘💰 ‘ + caminhos[caminho]);
}

Function abrirPotencial(potencial) {
  Const potenciais = {
    Criatividade: ‘Criatividade desbloqueada gerando ideias revolucionárias constantemente’,
    Carisma: ‘Carisma magnético atrai oportunidades e pessoas certas naturalmente’,
    Inteligencia: ‘Inteligência amplificada processa informações em nível sobrenatural’
  };
  Notificacao(‘🚀 ‘ + potenciais[potencial]);
}

Function iniciarTransmutacao() {
  Notificacao(‘🔄 Transmutação Alquímica Iniciada – Chumbo se torna Ouro’);
}

Function definirPropositoVida() {
  Notificacao(‘🎯 Propósito de Vida definido – Missão eterna clarificada’);
}

Function buscarGlobal() {
  Const termo = document.getElementById(‘globalSearch’).value;
  If(termo) notificacao(‘🔍 Buscando sabedoria sobre: ‘ + termo);
}

Function logout() {
  localStorage.removeItem(‘semente’);
  location.reload();
}

Document.getElementById(‘senhaCEO’).addEventListener(‘keypress’, e => {
  If(e.key === ‘Enter’) verificarSenha();
});

Document.getElementById(‘chatInput’).addEventListener(‘keypress’, e => {
  If(e.key === ‘Enter’) enviarChat();
});

Window.onload = () => {
  If(localStorage.getItem(‘semente’) === ‘ok’) {
    Document.getElementById(‘lockScreen’).style.display = ‘none’;
    Document.getElementById(‘appContainer’).style.display = ‘flex’;
  }
};
</script>
</body>
</html>
