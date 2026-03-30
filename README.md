<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<link href="https://fonts.googleapis.com/css2?family=DM+Serif+Display&family=DM+Mono:wght@400;500&family=DM+Sans:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
:root{--bg:#0d0f0e;--surf:#161918;--surf2:#1d201f;--bor:#262b29;--grn:#4ade80;--red:#f87171;--ylw:#fbbf24;--txt:#e8ede9;--muted:#6b7c72;--soft:#9cb3a2}
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
html,body{height:100%;background:var(--bg);color:var(--txt);font-family:'DM Sans',sans-serif;overflow:hidden}
.app{display:flex;flex-direction:column;height:100vh}
.hdr{border-bottom:1px solid var(--bor);padding:10px 16px;display:flex;align-items:center;gap:10px;background:var(--surf);flex-shrink:0}
.hico{width:30px;height:30px;background:linear-gradient(135deg,#4ade80,#16a34a);border-radius:8px;display:flex;align-items:center;justify-content:center;font-size:15px}
.htit{font-family:'DM Serif Display',serif;font-size:15px}
.hsub{font-size:9px;color:var(--muted);letter-spacing:.08em;text-transform:uppercase}
.hbadge{margin-left:auto;font-family:'DM Mono',monospace;font-size:10px;color:var(--grn);background:rgba(74,222,128,.08);border:1px solid rgba(74,222,128,.2);padding:3px 8px;border-radius:20px;display:flex;align-items:center;gap:5px}
.dot{width:5px;height:5px;border-radius:50%;background:var(--grn);animation:pulse 2s infinite}
@keyframes pulse{0%,100%{opacity:1}50%{opacity:.4}}
.layout{display:flex;flex:1;overflow:hidden}
.sidebar{width:205px;flex-shrink:0;border-right:1px solid var(--bor);background:var(--surf);overflow-y:auto}
.sidebar::-webkit-scrollbar{width:3px}
.sidebar::-webkit-scrollbar-thumb{background:var(--bor)}
.sb{padding:11px;border-bottom:1px solid var(--bor)}
.sbl{font-family:'DM Mono',monospace;font-size:9px;color:var(--muted);text-transform:uppercase;letter-spacing:.1em;margin-bottom:7px}
.crit{display:flex;gap:6px;align-items:flex-start;padding:4px 0;font-size:10px;color:var(--soft);border-bottom:1px solid var(--bor);line-height:1.4}
.crit:last-child{border-bottom:none}
.qbtn{width:100%;text-align:left;background:var(--surf2);border:1px solid var(--bor);color:var(--soft);padding:6px 8px;border-radius:6px;font-size:10px;font-family:'DM Sans',sans-serif;cursor:pointer;margin-bottom:4px;transition:all .15s;line-height:1.4}
.qbtn:hover{border-color:rgba(74,222,128,.35);color:var(--txt);background:rgba(74,222,128,.06)}
.main{flex:1;display:flex;flex-direction:column;overflow:hidden;min-width:0}
.msgs{flex:1;overflow-y:auto;padding:16px;display:flex;flex-direction:column;gap:12px}
.msgs::-webkit-scrollbar{width:4px}
.msgs::-webkit-scrollbar-thumb{background:var(--bor);border-radius:4px}
.welcome{max-width:400px;margin:20px auto;text-align:center}
.wico{font-size:36px;margin-bottom:10px}
.welcome h2{font-family:'DM Serif Display',serif;font-size:20px;margin-bottom:7px}
.welcome p{color:var(--muted);font-size:12px;line-height:1.65}
.msg{display:flex;gap:8px;max-width:700px;animation:fi .3s ease}
@keyframes fi{from{opacity:0;transform:translateY(5px)}to{opacity:1;transform:none}}
.msg.user{flex-direction:row-reverse;margin-left:auto}
.av{width:26px;height:26px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:12px;flex-shrink:0;margin-top:2px}
.msg.user .av{background:rgba(74,222,128,.15);border:1px solid rgba(74,222,128,.25)}
.msg.agent .av{background:var(--surf2);border:1px solid var(--bor)}
.mb{flex:1;min-width:0}
.mn{font-size:9px;color:var(--muted);margin-bottom:3px;font-family:'DM Mono',monospace}
.msg.user .mn{text-align:right}
.bubble{padding:9px 13px;border-radius:10px;font-size:12px;line-height:1.6;word-break:break-word}
.msg.user .bubble{background:rgba(74,222,128,.1);border:1px solid rgba(74,222,128,.2)}
.msg.agent .bubble{background:var(--surf);border:1px solid var(--bor);padding:0}
.rcard{border-radius:10px;overflow:hidden}
.rh{padding:10px 13px;display:flex;align-items:center;gap:7px;font-weight:600;font-size:13px}
.rh.qual{background:rgba(74,222,128,.12);border-bottom:1px solid rgba(74,222,128,.2)}
.rh.unqual{background:rgba(248,113,113,.12);border-bottom:1px solid rgba(248,113,113,.2)}
.rh.partial{background:rgba(251,191,36,.12);border-bottom:1px solid rgba(251,191,36,.2)}
.rbadge{padding:2px 8px;border-radius:20px;font-size:9px;font-family:'DM Mono',monospace;margin-left:auto;white-space:nowrap}
.bq{background:rgba(74,222,128,.15);color:var(--grn);border:1px solid rgba(74,222,128,.3)}
.bu{background:rgba(248,113,113,.15);color:var(--red);border:1px solid rgba(248,113,113,.3)}
.bp{background:rgba(251,191,36,.15);color:var(--ylw);border:1px solid rgba(251,191,36,.3)}
.rbody{padding:12px 13px;background:var(--surf);font-size:11px;color:var(--soft);line-height:1.75}
.twrap{padding:10px 13px}
.typing{display:flex;gap:4px;align-items:center}
.typing span{width:6px;height:6px;border-radius:50%;background:var(--muted);animation:bounce 1.4s infinite}
.typing span:nth-child(2){animation-delay:.2s}
.typing span:nth-child(3){animation-delay:.4s}
@keyframes bounce{0%,60%,100%{transform:none}30%{transform:translateY(-5px)}}
.input-area{padding:10px 14px 12px;border-top:1px solid var(--bor);background:var(--surf);flex-shrink:0}
.iwrap{display:flex;gap:7px;align-items:flex-end;background:var(--bg);border:1px solid var(--bor);border-radius:10px;padding:7px 9px;transition:border-color .2s}
.iwrap:focus-within{border-color:rgba(74,222,128,.4)}
textarea{flex:1;background:transparent;border:none;outline:none;color:var(--txt);font-family:'DM Sans',sans-serif;font-size:12px;resize:none;min-height:28px;max-height:90px;line-height:1.5;overflow-y:auto}
textarea::placeholder{color:var(--muted)}
.sbtn{width:28px;height:28px;border-radius:7px;background:var(--grn);border:none;color:#0d0f0e;cursor:pointer;display:flex;align-items:center;justify-content:center;font-size:14px;font-weight:700;transition:all .15s;flex-shrink:0}
.sbtn:hover{background:#22c55e;transform:scale(1.05)}
.sbtn:disabled{background:var(--bor);color:var(--muted);cursor:not-allowed;transform:none}
.hint{font-size:9px;color:var(--muted);margin-top:5px;text-align:center}
/* API KEY SETUP */
.setup-overlay{position:fixed;inset:0;background:var(--bg);display:flex;align-items:center;justify-content:center;z-index:100;padding:20px}
.setup-box{background:var(--surf);border:1px solid var(--bor);border-radius:16px;padding:32px;max-width:420px;width:100%;text-align:center}
.setup-icon{font-size:40px;margin-bottom:14px}
.setup-box h2{font-family:'DM Serif Display',serif;font-size:22px;margin-bottom:8px}
.setup-box p{color:var(--muted);font-size:12px;line-height:1.6;margin-bottom:20px}
.setup-input{width:100%;background:var(--bg);border:1px solid var(--bor);border-radius:8px;padding:10px 12px;color:var(--txt);font-family:'DM Mono',monospace;font-size:12px;outline:none;transition:border-color .2s;margin-bottom:10px}
.setup-input:focus{border-color:rgba(74,222,128,.4)}
.setup-input::placeholder{color:var(--muted)}
.setup-btn{width:100%;background:var(--grn);border:none;border-radius:8px;padding:11px;color:#0d0f0e;font-family:'DM Sans',sans-serif;font-size:13px;font-weight:600;cursor:pointer;transition:all .15s}
.setup-btn:hover{background:#22c55e}
.setup-note{font-size:10px;color:var(--muted);margin-top:10px;line-height:1.5}
.setup-note a{color:var(--grn);text-decoration:none}
.key-badge{display:flex;align-items:center;gap:6px;background:rgba(74,222,128,.06);border:1px solid rgba(74,222,128,.15);border-radius:8px;padding:6px 10px;margin-bottom:16px;cursor:pointer;transition:all .15s}
.key-badge:hover{border-color:rgba(74,222,128,.3)}
.key-text{font-family:'DM Mono',monospace;font-size:10px;color:var(--soft);flex:1;text-align:left;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.key-change{font-size:10px;color:var(--grn);flex-shrink:0}
</style>
</head>
<body>
<div class="app">
  <div class="hdr">
    <div class="hico">🤱</div>
    <div>
      <div class="htit">Agente de Qualificação</div>
      <div class="hsub">Salário Maternidade Sem Carência · HW Rocha</div>
    </div>
    <div class="hbadge"><div class="dot"></div>Online</div>
  </div>
  <div class="layout">
    <div class="sidebar">
      <div class="sb">
        <div class="sbl">Critérios</div>
        <div class="crit"><span>👤</span><span>Mulher grávida ou que já deu à luz</span></div>
        <div class="crit"><span>💼</span><span>Desempregada (foco da campanha)</span></div>
        <div class="crit"><span>📅</span><span>Bebê dentro do trimestre vigente</span></div>
        <div class="crit"><span>💳</span><span>Contribuição mês anterior no prazo</span></div>
        <div class="crit"><span>🔒</span><span>Mínimo 16 anos (ou emancipada)</span></div>
      </div>
      <div class="sb">
        <div class="sbl">Exemplos Rápidos</div>
        <button class="qbtn" onclick="fill('Grávida, 5 meses de gestação, desempregada há 3 meses, antes trabalhava de carteira assinada por 2 anos')">👶 Grávida desempregada</button>
        <button class="qbtn" onclick="fill('Bebê nasceu em fevereiro, mãe nunca trabalhou nem contribuiu, é dona de casa')">❌ Sem histórico</button>
        <button class="qbtn" onclick="fill('Bebê nasceu em janeiro, mãe trabalhava de carteira assinada até dezembro do ano passado')">⚡ Período de graça CLT</button>
        <button class="qbtn" onclick="fill('Mãe tem MEI aberto, bebê vai nascer em junho, está desempregada mas pagando o MEI em dia')">🏢 MEI ativa</button>
        <button class="qbtn" onclick="fill('Bebê nasceu em agosto do ano passado, mãe estava desempregada, nunca contribuiu')">📆 Fora do prazo</button>
        <button class="qbtn" onclick="fill('Mãe grávida de 8 meses, 17 anos, solteira, não é emancipada, nunca trabalhou')">⚠️ Menor de idade</button>
      </div>
      <div class="sb">
        <div class="sbl">Prazos — Mar/2026</div>
        <div class="crit"><span>📆</span><span>Mensal vence <strong style="color:var(--ylw)">dia 15</strong></span></div>
        <div class="crit"><span>📆</span><span>Trim Jan–Mar: <strong style="color:var(--ylw)">15/Abr</strong></span></div>
        <div class="crit"><span>💰</span><span>Guia: <strong style="color:var(--grn)">R$ 178,31/mês</strong></span></div>
        <div class="crit"><span>💰</span><span>Trimestral: <strong style="color:var(--grn)">R$ 534,93</strong></span></div>
        <div class="crit"><span>📋</span><span>Honorários: <strong style="color:var(--grn)">30%</strong> sobre parcelas</span></div>
      </div>
    </div>
    <div class="main">
      <div class="msgs" id="msgs">
        <div class="welcome">
          <div class="wico">🤱</div>
          <h2>Qualificação de Lead</h2>
          <p>Descreva a situação da cliente em texto.<br><br>O agente analisa e devolve o veredicto, possibilidades e os próximos passos exatos.</p>
        </div>
      </div>
      <div class="input-area">
        <div class="iwrap">
          <textarea id="txt" placeholder="Ex: Mãe grávida de 7 meses, desempregada há 2 meses, antes trabalhava CLT por 1 ano..." rows="1"
            onkeydown="onKey(event)" oninput="rsz(this)"></textarea>
          <button class="sbtn" id="sb" onclick="send()">➤</button>
        </div>
        <div class="hint">Enter para enviar · Shift+Enter nova linha</div>
      </div>
    </div>
  </div>
</div>
<script>
function rsz(el){el.style.height='auto';el.style.height=Math.min(el.scrollHeight,90)+'px'}
function onKey(e){if(e.key==='Enter'&&!e.shiftKey){e.preventDefault();send()}}
function fill(t){const el=document.getElementById('txt');el.value=t;rsz(el);el.focus()}
function scrollBot(){const m=document.getElementById('msgs');m.scrollTop=m.scrollHeight}

function addMsg(role,content,isH){
  const m=document.getElementById('msgs');
  const d=document.createElement('div');
  d.className='msg '+role;
  const av=role==='user'?'👤':'🤱';
  const nm=role==='user'?'Vendedor':'Agente IA';
  d.innerHTML='<div class="av">'+av+'</div><div class="mb"><div class="mn">'+nm+'</div><div class="bubble">'+(isH?content:esc(content))+'</div></div>';
  m.appendChild(d);scrollBot();
}
function esc(t){return t.replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;')}

function showT(){
  const m=document.getElementById('msgs');
  const d=document.createElement('div');d.className='msg agent';d.id='typing';
  d.innerHTML='<div class="av">🤱</div><div class="mb"><div class="mn">Agente IA</div><div class="bubble"><div class="twrap"><div class="typing"><span></span><span></span><span></span></div></div></div></div>';
  m.appendChild(d);scrollBot();
}
function hideT(){const t=document.getElementById('typing');if(t)t.remove()}

const SYS='Você é um agente especialista em qualificação de leads para a campanha de Salário Maternidade Sem Carência de um escritório de advocacia previdenciária (HW Rocha).\n\nCONTEXTO: O STF aplicou o princípio da isonomia e extinguiu a carência para salário maternidade do INSS. Mulheres com qualidade de segurada no mês anterior ao nascimento têm direito ao benefício.\n\nDATA ATUAL: 30 de março de 2026.\n\nREGRAS DE QUALIFICAÇÃO:\n\n1. PRÉ-REQUISITO: Deve ser mulher grávida ou que já deu à luz.\n\n2. IDADE: Menos de 16 anos = DESQUALIFICADA. Entre 16-17 anos: precisa ser emancipada (casada ou documento). Sem emancipação = precisa representação dos pais.\n\n3. SITUAÇÕES:\nA) DESEMPREGADA SEM CONTRIBUIÇÃO: Verificar quando parou de trabalhar. Calcular se ainda está dentro do prazo da contribuição do mês anterior ao nascimento.\nB) PERÍODO DE GRAÇA: Trabalhou CLT por 12+ meses → 12 meses de graça após demissão → QUALIFICADA ADM sem contribuir.\nC) MEI ATIVA: Contribuição do MEI conta (vence dia 20). Mês anterior pago em dia = QUALIFICADA.\nD) EMPREGADA CLT ATIVA: Tem direito pelo empregador. Não é foco desta campanha.\nE) SERVIDORA PÚBLICA: Regime próprio. Analisar caso a caso.\nF) EMPREGADA DOMÉSTICA: DESQUALIFICADA para esta campanha.\n\n4. PRAZOS:\n- Contribuição = mês ANTERIOR ao nascimento\n- Contribuição do mês do nascimento = JUDICIAL automaticamente\n- Mensal: vence dia 15 do mês seguinte\n- Trimestral: Jan-Mar 15/Abr | Abr-Jun 15/Jul | Jul-Set 15/Out | Out-Dez 15/Jan\n- INSS não permite guia futura, só no mês corrente\n- Não pagar antes do dia 1 do vencimento\n\n5. TIPOS:\n- QUALIFICADA ADM: contribuição mês anterior no prazo → administrativo\n- QUALIFICADA JUDICIAL: mês anterior venceu mas no trimestre → trimestral possível → judicial\n- VERIFICAR MAIS: faltam informações\n- DESQUALIFICADA: fora de todos os prazos, sem período de graça\n\n6. VALORES: Guia R$178,31/mês | Trimestral R$534,93 | Honorários 30% sobre parcelas\n\n7. SEMPRE PERGUNTAR: outros filhos anteriores (pode ter benefício não recebido).\n\nFORMATO OBRIGATÓRIO:\n**VEREDICTO:** [QUALIFICADA ADM / QUALIFICADA JUDICIAL / VERIFICAR MAIS / DESQUALIFICADA]\n\n**Por quê:** [1-2 frases]\n\n**Próximos passos:**\n1. ação\n2. ação\n\n**Perguntas que ainda faltam:** (só se necessário)\n- pergunta\n\n**Alternativas:** (só se desqualificada/judicial)\ntexto\n\nPortuguês do Brasil, linguagem de vendedor, emojis, direto ao ponto.';

async function send(){
  const input=document.getElementById('txt');
  const text=input.value.trim();
  if(!text)return;
  const btn=document.getElementById('sb');btn.disabled=true;
  addMsg('user',text,false);
  input.value='';rsz(input);showT();
  try{
    const resp=await fetch('https://api.anthropic.com/v1/messages',{
      method:'POST',
      headers:{'Content-Type':'application/json'},
      body:JSON.stringify({model:'claude-sonnet-4-20250514',max_tokens:1000,system:SYS,messages:[{role:'user',content:text}]})
    });
    const data=await resp.json();
    hideT();
    const raw=data.content?data.content.map(function(b){return b.text||''}).join(''):'Erro ao obter resposta.';
    addMsg('agent',render(raw),true);
  }catch(err){
    hideT();
    addMsg('agent','⚠️ Erro de conexão. Tente novamente.',false);
  }
  btn.disabled=false;scrollBot();
}

function render(text){
  const up=text.toUpperCase();
  var vc='partial',bc='bp',vl='VERIFICAR MAIS';
  if(up.indexOf('DESQUALIFICADA')>=0){vc='unqual';bc='bu';vl='DESQUALIFICADA ❌'}
  else if(up.indexOf('QUALIFICADA JUDICIAL')>=0||(up.indexOf('JUDICIAL')>=0&&up.indexOf('DESQUALIFICADA')<0)){vc='partial';bc='bp';vl='QUALIFICADA JUDICIAL ⚠️'}
  else if(up.indexOf('QUALIFICADA ADM')>=0||(up.indexOf('QUALIFICADA')>=0&&up.indexOf('JUDICIAL')<0&&up.indexOf('DESQUALIFICADA')<0)){vc='qual';bc='bq';vl='QUALIFICADA ADM ✅'}
  var icon=vc==='qual'?'✅':vc==='unqual'?'❌':'⚠️';
  var html=text
    .replace(/\*\*(.+?)\*\*/g,'<strong style="color:var(--txt)">$1</strong>')
    .replace(/\*(.+?)\*/g,'<em>$1</em>')
    .replace(/^#{1,3}\s+(.+)$/gm,'<div style="font-weight:600;color:var(--txt);margin:9px 0 3px;font-size:11px;">$1</div>')
    .replace(/^[-•]\s+(.+)$/gm,'<div style="display:flex;gap:5px;padding:2px 0"><span style="color:var(--grn);flex-shrink:0">▸</span><span>$1</span></div>')
    .replace(/^\d+\.\s+(.+)$/gm,'<div style="display:flex;gap:5px;padding:3px 0"><span style="color:var(--grn);flex-shrink:0;font-size:10px;padding-top:2px">●</span><span>$1</span></div>')
    .replace(/\n\n+/g,'<br>').replace(/\n/g,'<br>');
  return '<div class="rcard"><div class="rh '+vc+'">'+icon+' Análise do Lead<span class="rbadge '+bc+'">'+vl+'</span></div><div class="rbody">'+html+'</div></div>';
}
</script>
</body>
</html>
