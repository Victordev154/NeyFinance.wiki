# Documentação do Endpoint de Usuários

Endpoint responsável pelo controle de acessos, privacidade e organização dos novos perfis dentro da plataforma NeyFinance.

### POST /api/usuarios
Efetua o registro de uma nova credencial de usuário na aplicação.

#### Estrutura do Request Body (JSON)
* nome (String, Obrigatório): Nome completo do usuário.
* email (String, Obrigatório): Endereço eletrônico que servirá de login único. Não pode se repetir no banco de dados.
* senha (String, Obrigatório): Senha de acesso do usuário.

#### Exemplo de Payload Válido
```json
{
  "nome": "Victor Dev",
  "email": "victor.dev@neyfinance.com",
  "senha": "senhaSegura123"
}