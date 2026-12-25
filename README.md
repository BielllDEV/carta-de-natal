# Carta de Natal

Carta interativa para celular: toque no envelope, digite a senha, o papel sai, se desdobra e mostra o texto, com sons sincronizados.

Abra o `index.html` no navegador. Não precisa instalar nada.

## Como editar

- **Texto:** fica criptografado (PBKDF2-SHA256 com 600 mil iterações + AES-256-GCM; base64 de sal de 16 bytes, IV de 12 bytes e texto cifrado) no `<template id="carta">`. Para mudar o texto ou a senha, gere esse bloco de novo. Nunca escreva a senha neste repositório.
- **Cores e fontes:** bloco `IDENTIDADE`
- **Volume dos sons:** `VOLUME`, de 0 a 1

## As duas cartas

- **Creme, sem senha:** texto no `<template id="hoje">` e foto no arquivo `foto.jpg` (vertical, 4:5). Sem a foto, a carta abre só com o texto.
- **Vermelha, com senha:** texto criptografado no `<template id="carta">`.
- `hoje/` só redireciona para a página principal.
