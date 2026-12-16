# Site público Ateliê Tech

Site institucional em Vue 3 e Vite, separado do repositório [Ateliê Tech](https://github.com/frinhanifrinhani/atelietech), que contém a API e a aplicação operacional.

## Desenvolvimento local

1. Instale Node.js compatível com o projeto e execute `npm ci`.
2. Copie `.env.example` para `.env` e configure `VITE_API_BASE_URL` com a URL base da API, incluindo a versão. Em produção, use `https://api.atelietech.online/v1`.
3. Execute `npm run dev -- --port 5173 --strictPort` e abra o endereço apresentado pelo Vite. A aplicação operacional normalmente usa a porta 5174.

O formulário de contato chama `POST /contact/whatsapp` na URL base da API. A origem do site precisa estar autorizada na configuração de CORS do backend. Reinicie o Vite após alterar variáveis de ambiente. Para compatibilidade, `VITE_API_HOST` continua funcionando quando `VITE_API_BASE_URL` não estiver definido.

## Compilação e publicação

Execute `npm ci` e `npm run build`. Publique o conteúdo de `dist/` no servidor do site. Configure `VITE_API_BASE_URL` antes da compilação: variáveis `VITE_*` são públicas e incorporadas ao código gerado. Verifique HTTPS, CORS e o fluxo de contato após a publicação.

As orientações compartilhadas sobre API e infraestrutura permanecem no [guia de implantação do sistema](https://github.com/frinhanifrinhani/atelietech/blob/main/docs/deploy/guia-implantacao.md).
