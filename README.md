# Site público Ateliê Tech

Site institucional em Vue 3 e Vite, separado do repositório [Ateliê Tech](https://github.com/frinhanifrinhani/atelietech), que contém a API e a aplicação operacional.

## Desenvolvimento local

1. Instale Node.js compatível com o projeto e execute `npm ci`.
2. Copie `.env.example` para `.env` e ajuste `VITE_API_HOST` para a origem da API, sem o caminho `/api/v1`. No Laragon, use `http://api.atelietech.local`.
3. Execute `npm run dev -- --port 5173 --strictPort` e abra o endereço apresentado pelo Vite. A aplicação operacional normalmente usa a porta 5174.

O formulário de contato chama `POST /api/v1/contact/whatsapp` na API. A origem do site precisa estar autorizada em `PUBLIC_SITE_ORIGIN` na configuração de CORS do backend. Reinicie o Vite após alterar variáveis de ambiente.

## Compilação e publicação

Execute `npm ci` e `npm run build`. Publique o conteúdo de `dist/` no servidor do site. Configure `VITE_API_HOST` antes da compilação: variáveis `VITE_*` são públicas e incorporadas ao código gerado. Se a API estiver na mesma origem, deixe a variável vazia. Verifique HTTPS, CORS e o fluxo de contato após a publicação.

As orientações compartilhadas sobre API e infraestrutura permanecem no [guia de implantação do sistema](https://github.com/frinhanifrinhani/atelietech/blob/main/docs/deploy/guia-implantacao.md).
