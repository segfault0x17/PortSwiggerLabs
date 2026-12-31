# Broken brute-force protection, multiples credentiais per Request

• O alvo possuía proteção contra brute-force, bloqueando novas tentativas após 3 falhas.

• Observei que o rate limiting se comportava de forma diferente conforme a quantidade de requisições.

• Analisei o login.js e identifiquei que o formulário serializava os dados como JSON.

• Testei o envio de múltiplas senhas em um único array no campo password.

• A proteção contabilizava requisições, permitindo explorar a diferença entre tentativas individuais e múltiplas credenciais por request.

• Ao enviar a wordlist, observei um 302 Found redirecionando para /my-account?id=carlos, acompanhado de um Set-Cookie.

• Reutilizei o cookie de sessão no navegador e obtive acesso à conta, sem precisar descobrir a senha em texto claro.

Takeaway: rate limiting aplicado incorretamente pode ser contornado quando a aplicação processa múltiplas tentativas em uma única requisição.
