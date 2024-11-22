<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/cauej/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/cauej/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:"\.";}
@page
	{margin:.79in .51in .79in .51in;
	mso-header-margin:.31in;
	mso-footer-margin:.31in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{white-space:normal;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


Identifição | Função | Atores | Pré-condição | Pós-condição | Fluxo Principal | Fluxo Alternativo
-- | -- | -- | -- | -- | -- | --
UC-01 - Controle da Sala de comando | Controle centralizado na sala de comando | Usuário master, operador | Sistema operacional na sala | Controle é realizado com sucesso | 1. Operador acessa o painel na   sala de comando.      2. Operador seleciona o elevador que deseja controlar.     3. Operador envia comandos de movimentação ou configuração.     4. Sistema executa as ações solicitadas.     5. Sistema confirma o sucesso das ações no painel. | 2a. Caso o painel esteja   indisponível:     2a.1. Operador tenta reiniciar o sistema.     2a.2. Se a reinicialização falhar, o controle manual é acionado até   resolução.
UC-02 - Acessar sistema | Acesso individualizado ao sistema | Usuário master, operador | Usuário deve possuir credenciais | Usuário acessa conforme autorizado | 1. Usuário acessa o terminal de   login.     2. Usuário insere suas credenciais (nome e senha).     3. Sistema valida as credenciais fornecidas.     4. Sistema concede acesso ao usuário com nível de permissão configurado. | 3a. Caso as credenciais sejam   inválidas:     3a.1. Sistema exibe mensagem de erro.     3a.2. Usuário é solicitado a tentar novamente ou recuperar as credenciais.
UC-03 - Registrar Logs | Registro de logs auditáveis | Usuário master, operador | Ações de controle realizadas | Logs são armazenados para auditoria | 1. Usuário executa uma ação de   controle no sistema.     2. Sistema registra a ação realizada em um log auditável.     3. Sistema armazena o log com timestamp e identificador do usuário. | 2a. Caso o registro de log   falhe:     2a.1. Sistema notifica o usuário sobre a falha.     2a.2. Usuário informa a equipe de suporte para resolução do problema.
UC-04- Chamar elevador | Chamada do elevador via botoeira externa | Usuário comum | Elevador disponível para movimentação | Elevador se move para o andar solicitado | 1. Usuário pressiona o botão de   chamada no painel externo.     2. Sistema identifica o andar solicitado.      3. Elevador é acionado e se desloca até o andar solicitado.     4. Porta do elevador abre automaticamente no andar. | 3a. Caso o elevador esteja   ocupado:     3a.1. Sistema informa o status de ocupação no painel.     3a.2. Usuário aguarda ou utiliza outro elevador disponível.
UC-05 - Configurar quantidade | Configuração da quantidade de elevadores | Usuário master | Sistema acessível na sala de comando | Configuração salva com sucesso | 1. Master acessa o painel de   configuração.     2. Master seleciona a opção de configuração de elevadores.     3. Master define a quantidade de elevadores ativos.     4. Sistema aplica a configuração e confirma a operação. | 3a. Caso o sistema apresente   erro:     3a.1. Master reinicia o painel de controle.     3a.2. Master reconfigura manualmente após a reinicialização.
UC-06 - Divisao de servico | Divisão de serviço por andares | Usuário master | Sistema funcional na sala de comando | Divisão configurada com sucesso | 1. Master acessa a opção de   divisão de andares no painel.     2. Master seleciona os andares atribuídos a cada elevador.     3. Sistema aplica as divisões configuradas.     4. Sistema confirma a aplicação e exibe relatório no painel. | 2a. Caso a configuração esteja   incorreta:     2a.1. Sistema alerta para inconsistências.     2a.2. Master ajusta a configuração e reenvia para validação.
UC-07 - Acesso VIP | Acesso VIP com reconhecimento facial | Usuário VIP | Elevador equipado com câmera ativa e configurada | Usuário reconhecido e acesso permitido | 1. Usuário VIP entra no   elevador.     2. Câmera do elevador realiza a análise facial.     3. Sistema valida a identidade do usuário.     4. Sistema permite a seleção de andares VIP e movimenta o elevador. | 3a. Caso o reconhecimento   falhe:     3a.1. Sistema exibe mensagem de erro no display interno.     3a.2. Usuário é orientado a usar outro método de autenticação ou acessar   suporte.
UC-08 - Exibir status | Exibição de status no display interno | Usuário comum | Elevador em funcionamento | Informações exibidas corretamente | 1. Elevador inicia   movimentação.     2. Sistema atualiza o display interno com o andar atual e os próximos   destinos.     3. Usuário visualiza as informações e acompanha o trajeto. | 2a. Caso o display falhe:     2a.1. Sistema emite alerta no painel de comando.     2a.2. Operador é notificado para realizar manutenção.
UC-09 - Indicador externo | Indicador externo de sentido e andar | Usuário comum | Elevador operacional | Indicador externo exibe sentido e andar atual | 1. Elevador inicia   movimentação.     2. Sistema atualiza o painel externo com o sentido (subindo/descendo) e   andar atual.     3. Usuário utiliza as informações para decidir qual elevador utilizar. | 2a. Caso o painel externo   apresente erro:     2a.1. Sistema emite alerta para a sala de comando.     2a.2. Técnico realiza manutenção para corrigir o problema.
UC-10 - Procedimentos em incendio | Procedimentos em caso de incêndio | Usuário master, operador | Incêndio detectado ou sinal de alarme ativado | Elevadores descem ao térreo e abrem as portas | 1. Sistema detecta alarme de   incêndio ou operador aciona o botão de emergência.     2. Sistema desativa os controles dos andares e direciona todos os   elevadores ao térreo.     3. Elevadores chegam ao térreo e abrem as portas automaticamente. | 2a. Caso o sistema falhe:     2a.1. Operador ativa manualmente o protocolo de emergência.     2a.2. Passageiros são orientados a evacuar pelas escadas de emergência.
UC-11 - Procedimentos em emergencias | Procedimentos em outras emergências | Usuário master, operador | Emergência identificada | Elevadores param no andar mais próximo e liberam passageiros | 1. Operador aciona comando de   emergência ou sistema identifica situação anormal.     2. Elevadores se deslocam ao andar mais próximo e abrem as portas.     3. Passageiros evacuam o elevador. | 2a. Caso os elevadores estejam   inoperantes:     2a.1. Operador ativa protocolo de evacuação manual.     2a.2. Equipe de suporte auxilia na evacuação dos passageiros.
UC-12 - Controlar carga | Controle de carga máxima | Usuário comum, operador | Elevador em operação | Operação suspensa até normalização da carga | 1. Passageiros entram no   elevador.     2. Sistema verifica o peso total no elevador.     3. Caso o peso esteja dentro do limite, o elevador inicia a movimentação. | 2a. Caso o peso exceda o   limite:     2a.1. Sistema emite alerta visual e sonoro.     2a.2. Elevador bloqueia o funcionamento até que o peso seja reduzido.
UC-13 - Exibir data | Exibição de data/hora do último login | Usuário master, operador | Usuário realizou login anteriormente | Data e hora exibidas corretamente | 1. Usuário acessa o painel do   sistema.     2. Sistema exibe a data e hora do último login no painel.     3. Usuário confirma as informações exibidas. | 2a. Caso as informações estejam   indisponíveis:     2a.1. Sistema exibe mensagem de erro e notifica o suporte técnico.     2a.2. Operador realiza manutenção para restaurar a funcionalidade.



</body>

</html>
