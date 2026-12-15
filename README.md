# Admin Dashboard

[Experimentar o painel](https://admin-dashboard-sigma-one-21.vercel.app/)

Painel de gestão de usuários desenvolvido com React 19, TypeScript, Vite, React Router e Tailwind CSS 4.

## Como explorar

1. Entre com `fernanda.lima@email.com` e uma senha fictícia não vazia.
2. Confira os indicadores e abra a lista de usuários.
3. Combine a busca por nome com os filtros de perfil e status. Navegue pelas páginas da tabela.
4. Experimente cadastrar um usuário e excluir um registro com confirmação.

O login é simulado. A sessão fica no `localStorage` e os usuários são mantidos em memória. Recarregar a página restaura os dados de exemplo. Use apenas dados fictícios.

## Desenvolvimento local

```bash
git clone https://github.com/Luiz-de-Lima/admin-dashboard.git
cd admin-dashboard
npm ci
npm run dev
```

Execute `npm run lint` para verificar o código e `npm run build` para validar os tipos e gerar a versão de produção.

## Organização

- [Serviços](src/services/useServices.ts) reúne os dados de exemplo e as operações de consulta, filtragem e exclusão.
- [Páginas](src/pages) e [componentes](src/components) separam as telas dos elementos reutilizáveis.
- [Rotas](src/routes) organiza a navegação do painel.
