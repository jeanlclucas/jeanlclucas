# Olá, eu sou o Jean Lucas

Sou formado em Ciência da Computação e inicio a pós-graduação em cibersegurança em 2027.

Trabalho como técnico de TI em Curitiba, atendendo chamados N1 e N2. Também desenvolvo sistemas web, APIs, automações e chatbots.

No trabalho, também faço varreduras de segurança na rede, com autorização do meu gestor, e entrego um relatório com o que encontrei. Uso o Wireshark para analisar o tráfego e o Nmap para mapear portas e serviços.

> **English:** I have a degree in Computer Science and work as an IT support technician in Curitiba, Brazil. I also build web systems, APIs and chatbots. At work, I run authorized network scans with Nmap, analyze traffic with Wireshark and report what I find. In 2027, I will start a postgraduate program in cybersecurity.

## Projetos

### [AgroSafe](https://github.com/jeanlclucas/agrosafe)

[![Portaria do AgroSafe bloqueando uma entrada e depois liberando com a justificativa do gestor](https://raw.githubusercontent.com/jeanlclucas/agrosafe/main/docs/images/portaria.gif)](https://agrosafe-demo.vercel.app)

Controle de entrada em granjas. Quem esteve em uma granja precisa esperar um prazo antes de entrar em outra, para não levar doenças. O sistema identifica a pessoa pelo rosto ou CPF, calcula o prazo e libera ou bloqueia a entrada.

- **Segurança:** senhas com Argon2, dados do rosto criptografados, três perfis de acesso e registro de quem fez o quê.
- **Qualidade:** testes automáticos das regras, da API e das telas, que rodam a cada envio no GitHub.
- **Tecnologias:** React, TypeScript, Node.js, Fastify, PostgreSQL e Prisma.

**[Testar a demonstração](https://agrosafe-demo.vercel.app)**, com pessoas e granjas fictícias. O servidor é gratuito e pode levar cerca de um minuto para abrir na primeira vez.

### [Perícia de boleto](https://github.com/jeanlclucas/pericia-de-boleto)

[![Boleto fictício antes e depois da alteração, com o QR Code trocado marcado nas duas versões](https://raw.githubusercontent.com/jeanlclucas/pericia-de-boleto/main/docs/imagens/qr-trocado.png)](https://jeanlclucas.github.io/pericia-de-boleto/)

Lê um boleto em PDF e procura sinais de que ele foi alterado. Recupera versões anteriores guardadas no próprio arquivo e compara o código de barras, a linha digitável, o Pix e o texto.

- **Desafio:** um PDF de menos de 1 KB fazia o navegador gastar mais de 5 GB de memória. Coloquei limites de tamanho e de tempo, com testes para isso não voltar.
- **Segurança:** o arquivo não sai do computador de quem usa, e um modelo de ameaças mostra o que o programa encontra e o que ainda passa.
- **Qualidade:** mais de 100 testes do código, e a tela testada em três navegadores.
- **Tecnologias:** TypeScript, Node.js, pdf.js, Vite e Playwright.

**[Testar no navegador](https://jeanlclucas.github.io/pericia-de-boleto/)**, com boletos fictícios. Ele aponta sinais, mas não garante que um boleto é verdadeiro.

### [Assistente de TI para Google Chat](https://github.com/jeanlclucas/assistente-ti-google-chat)

Versão genérica, feita para portfólio, de um chatbot de suporte que desenvolvi no meu trabalho. A versão original está em uso lá.

O assistente conversa com o usuário, orienta nos problemas mais simples e, quando precisa de um técnico, abre o chamado no GLPI depois da confirmação da pessoa.

- **Desafio:** quando o GLPI falhava, a conversa se perdia. Encontrei a causa pelos logs, corrigi e criei um teste para o erro não voltar.
- **Segurança e qualidade:** esconde senhas que reconhece na conversa, separa conversas privadas de grupos e tem mais de 50 testes automáticos.
- **Tecnologias:** Google Apps Script, JavaScript, Gemini e API do GLPI.

## Tecnologias

| Área | Tecnologias |
| --- | --- |
| Desenvolvimento | JavaScript, TypeScript, React, Node.js, SQL |
| Automação | Google Apps Script, integração entre APIs, Gemini |
| Suporte de TI | GLPI, Google Workspace, Active Directory, Windows Server, Linux |
| Redes e segurança | Wireshark, Nmap, DHCP, VPN, SSH, MikroTik (laboratório) |

Também sou fundador da Well's, uma empresa de tecnologia em fase inicial.

## Contato

[LinkedIn](https://www.linkedin.com/in/jean-lucas-carvalho/)
