# Aplicação Aérea — Usina São Luiz

Sistema web com login para a equipe de aplicação aérea:

- **Plano de voo:** sequência de OS por aeronave, voos e mapa.
- **Registro diário:** horários, clima, áreas aplicadas por dia e progresso da campanha.
- **Alterações:** histórico de quem mudou o quê e quando, com opção de voltar a versões anteriores.
- **Usuários:** cadastro livre, com acesso liberado só depois que um administrador aprova.

Os dados ficam no Firebase (Cloud Firestore) e só são lidos por usuários aprovados.
Este repositório tem apenas o código, sem dados da operação.

Configuração passo a passo: veja o [GUIA.md](GUIA.md).

## Arquivos

| Arquivo | O que é |
|---|---|
| `index.html` | Login, abas, histórico de alterações e usuários. No começo dele fica o bloco de configuração do Firebase |
| `plano-voo.html` | Plano de voo |
| `registro-diario.html` | Registro diário de aplicação |
| `firestore.rules` | Regras de segurança do banco de dados |

As duas páginas têm no começo um pequeno script que repassa ao `index.html` tudo o que elas gravam, para ir para a nuvem.
