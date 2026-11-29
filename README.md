# Auto Serviço Mecânica

Oficina automotiva digital para o cliente consultar serviços, cadastrar o veículo e acompanhar a matrícula.

📂 **Repositório:** [github.com/JorgeRamalho/Autoservicemecanica](https://github.com/JorgeRamalho/Autoservicemecanica)

## Sobre

O projeto reúne o catálogo da oficina e o cadastro do cliente em um só lugar. A matrícula nasce no registro, o endereço é preenchido pelo CEP e o acesso vale por e-mail, CPF ou matrícula. Se a API estiver desligada, o front-end segue no modo local do navegador.

## Funcionalidades

- Página inicial com serviços em destaque e vitrine das marcas atendidas
- Catálogo com revisão, troca de óleo, elétrica, alinhamento e balanceamento, ar-condicionado, freios, diagnóstico computadorizado e ordem de serviço digital, cada item com preço de referência
- Cadastro com CPF, telefone, endereço pelo CEP, dados do veículo, perfil (cliente, mecânico ou administrador) e matrícula automática
- Acesso por e-mail, CPF ou matrícula, com opção de permanecer conectado por 30 dias
- Painel com totais de usuários, clientes, serviços e agendamentos, dados do cadastro e lista de usuários
- API com senha protegida por bcrypt e sessão JWT; sem a API, o cadastro fica gravado no navegador

## Tecnologias

- HTML, CSS e JavaScript
- React e TypeScript
- Vite e React Router
- Node.js e Express
- JWT e bcrypt
- Consulta de endereço pela API ViaCEP

## Como executar

```bash
git clone https://github.com/JorgeRamalho/Autoservicemecanica.git
cd Autoservicemecanica
npm install
npm install --prefix backend
npm run dev:all
```

O aplicativo abre em `http://localhost:5173`. A API sobe em `http://localhost:3001`.

O comando `npm run dev` inicia só o front-end. Sem a API, cadastro e acesso usam o modo local do navegador.

## Estrutura do projeto

| Pasta ou arquivo | Função |
| --- | --- |
| `index.html` | Entrada do site |
| `src/` | Páginas, formulários e chamadas do front-end |
| `css3/` | Estilos da interface |
| `public/` | Logo, ícone e imagens das marcas |
| `backend/` | API de cadastro, acesso e painel |

## Autor

**Jorge R. Barbosa**  
💼 LinkedIn: [jorge-ramalho-barbosa-aabb0417b](https://www.linkedin.com/in/jorge-ramalho-barbosa-aabb0417b/)  
👾 GitHub: [JorgeRamalho](https://github.com/JorgeRamalho)  
☎️ Contato: (41) 99143-4153

## Licença

Este projeto está sob a licença MIT.
