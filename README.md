# admin-my-users

## Objetivo

Administra usuários dos domínios `example.local` e `secondary.dom`: reseta senha de usuário/conta de serviço (com senha aleatória) e adiciona usuário a um grupo de domínio, notificando por e-mail.

## Como funciona

O playbook (`win.yml`) roda em `localhost` e inclui, conforme necessário:

1. `resetuser`: gera uma senha aleatória de 8 caracteres, reseta a senha do usuário `resetuser` no domínio (`orizon.local`/`secondary.dom`, exceto contas `svc*`) marcando-a como expirada, e envia a nova senha por e-mail para o próprio usuário.
2. `resetsvc` (hoje comentada no playbook): mesma coisa para conta de serviço, com senha de 32 caracteres, sem expiração e sem permitir troca pelo usuário, notificando por e-mail o solicitante (não a conta de serviço).
3. `groups`: adiciona o usuário ao grupo de domínio informado (`grp`).

## Requisitos

- Acesso WinRM a um domain controller de cada domínio.
- Um servidor de relay SMTP configurado.
- Um arquivo `group_vars/all.yml` local, criptografado com `ansible-vault`, com as variáveis reais.

## Uso

```bash
ansible-playbook win.yml \
  --vault-password-file .vault_pass \
  -e dominio=example.local \
  -e resetuser=usuario.sobrenome \
  -e grp=GRP-EXEMPLO
```

## Variáveis

- `dominio`: `example.local` ou `secondary.dom`. Obrigatório.
- `resetuser`: usuário a resetar/adicionar ao grupo.
- `grp`: grupo de domínio a adicionar o usuário.
- `tipo`: `servico` para acionar a role `resetsvc` (atualmente comentada no playbook).
- `usero` / `passo`: credencial de acesso ao domain controller de `example.local` (vault, `group_vars/all.yml`).
- `userp` / `passp`: credencial de acesso ao domain controller de `secondary.dom` (vault, `group_vars/all.yml`).
- `tower_user_name`: usado como remetente do e-mail de aviso.

## Segurança

Hostnames internos dos domain controllers (`lincoln01.orizon.local`, `BARUERI12.polimed.dom`) e o servidor de relay SMTP (`relay-prd.orizon.local`) foram substituídos por valores genéricos. O domínio da empresa (`orizon.local`, `orizon.com.br`) e o nome do parceiro (`polimed.dom`) foram genericizados. O `group_vars/all.yml` é um arquivo inteiro criptografado com `ansible-vault` e foi mantido como está.
