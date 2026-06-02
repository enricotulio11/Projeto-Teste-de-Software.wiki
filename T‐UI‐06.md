<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Modelagem de Teste de Interface — Cadastro de Usuário: Senhas Diferentes</h1>
<h2>Teste</h2>
<p><strong>T-UI-06 — Cadastro com senhas diferentes exibe erro de validação</strong></p>
<h2>Responsável</h2>
<p>Arthur Silva</p>
<h2>Interface testada</h2>
<pre><code class="language-text">/cadastro
</code></pre>
<h2>Técnica utilizada</h2>
<p>Análise de Valor Limite.</p>
<h2>Objetivo da modelagem</h2>
<p>Validar que o sistema rejeita a tentativa de cadastro quando o campo de confirmação de senha é preenchido com um valor diferente do campo de senha, exibindo a mensagem de erro apropriada e mantendo o usuário na tela de cadastro.</p>
<h2>Tabela de análise de valor limite</h2>

Campo | Partição inválida | Partição válida (limite) | Resultado esperado quando na partição inválida
-- | -- | -- | --
Confirmação de senha | Valor diferente do informado em Senha (ex: abc456) | Valor exatamente igual ao informado em Senha (ex: abc123) | Exibir mensagem As senhas não coincidem e bloquear a criação da conta


<h2>Fluxo modelado</h2>
<ol>
<li>Acessar a tela de cadastro (<code>/cadastro</code>).</li>
<li>Informar nome completo válido.</li>
<li>Informar CPF válido (11 dígitos).</li>
<li>Informar e-mail em formato válido.</li>
<li>Informar senha que atenda ao tamanho mínimo exigido.</li>
<li>Informar uma confirmação de senha <strong>diferente</strong> da senha informada anteriormente.</li>
<li>Submeter o formulário de cadastro.</li>
<li>Verificar se a mensagem <code>As senhas não coincidem</code> é exibida na tela.</li>
</ol>
<h2>Resultado esperado</h2>
<pre><code class="language-text">O cadastro não é concluído. A mensagem "As senhas não coincidem" é exibida na tela e o usuário permanece na página /cadastro, sem redirecionamento para /dashboard.
</code></pre>
<h2>Critério de aprovação</h2>
<p>O teste será considerado aprovado se, após o envio do formulário com o campo Confirmação de senha contendo um valor diferente do campo Senha, o sistema exibir a mensagem <strong>"As senhas não coincidem"</strong> e não realizar o redirecionamento para <code>/dashboard</code>, mantendo o usuário na página de cadastro.</p></body></html><!--EndFragment-->
</body>
</html>