<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Modelagem de Teste de Interface — Cadastro de Usuário: Campos Válidos</h1>
<h2>Teste</h2>
<p><strong>T-UI-05 — Cadastro com todos os campos válidos</strong></p>
<h2>Responsável</h2>
<p>Arthur Silva</p>
<h2>Interface testada</h2>
<pre><code class="language-text">/cadastro
/dashboard
</code></pre>
<h2>Técnica utilizada</h2>
<p>Análise de Valor Limite.</p>
<h2>Objetivo da modelagem</h2>
<p>Validar que, ao preencher o formulário de cadastro com todos os campos contendo valores dentro das partições válidas (limites aceitos pelo sistema), a conta é criada com sucesso e o usuário é redirecionado automaticamente para a área autenticada.</p>
<h2>Tabela de análise de valor limite</h2>

Campo | Partição inválida (abaixo do limite) | Partição válida (limite / valor típico) | Partição inválida (acima do limite)
-- | -- | -- | --
Nome | Vazio | Neymar Junior (preenchido, dentro do tamanho permitido) | Acima do tamanho máximo permitido
CPF | Menos de 11 dígitos | 65365293088 (exatamente 11 dígitos) | Mais de 11 dígitos
E-mail | Sem @ ou sem domínio | ney@email.com (formato válido) | Formato inválido
Senha | Menos de 6 caracteres | abc123 (≥ 6 caracteres) | —
Confirmação de senha | Diferente da senha | abc123 (igual à senha) | Diferente da senha


<h2>Fluxo modelado</h2>
<ol>
<li>Acessar a tela de cadastro (<code>/cadastro</code>).</li>
<li>Informar nome completo válido.</li>
<li>Informar CPF válido (11 dígitos).</li>
<li>Informar e-mail em formato válido.</li>
<li>Informar senha que atenda ao tamanho mínimo exigido.</li>
<li>Informar confirmação de senha igual à senha.</li>
<li>Submeter o formulário de cadastro.</li>
<li>Aguardar o redirecionamento para <code>/dashboard</code>.</li>
</ol>
<h2>Resultado esperado</h2>
<pre><code class="language-text">A conta é criada com sucesso e o usuário é redirecionado automaticamente para a página /dashboard.
</code></pre>
<h2>Critério de aprovação</h2>
<p>O teste será considerado aprovado se, após o envio do formulário com todos os campos preenchidos dentro das partições válidas, o sistema redirecionar o usuário para a página <code>/dashboard</code>, indicando que a conta foi criada com sucesso.</p></body></html><!--EndFragment-->
</body>
</html>