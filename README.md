# Painel e robô SDR Tec2Cloud

Automação de prospecção (SDR) que saiu de um chat e virou duas peças:

- **Painel** (`painel/index.html`): site que roda na conta Claude como artifact. Tem fila de aprovação de e-mails, placar da semana, respostas, vagas, pendências, exclusões, histórico das execuções, exportação em CSV e um chat para mudar as regras do robô.
- **Robô** (`robo/tec2cloud-sdr-robo/SKILL.md`): Skill que roda no app Claude do computador como tarefa agendada. Ela lê as regras e a fila do painel, envia e-mail (Outlook Web, com o institucional anexado) e WhatsApp (WhatsApp Web) pelo Chrome com Claude in Chrome, mapeia vagas e grava os resultados de volta no painel.

## Estrutura

| Caminho | O que é |
|---|---|
| `painel/index.html` | Página do painel. Usa as capacidades `db`, `sample`, `downloads` e `desktop` do artifact. |
| `painel/regras-iniciais/*.json` | Regras que foram carregadas na coleção `regras` do painel na criação. |
| `robo/tec2cloud-sdr-robo/SKILL.md` | A Skill do robô. Para instalar, compacte a pasta `tec2cloud-sdr-robo` em `.zip` e envie em *Configurações → Capacidades → Skills* no app Claude. |

## O que não está no repositório

A pasta `privado/` fica fora do git (veja `.gitignore`). Ela guarda o playbook copiado, a base de empresas e os dados de contatos, com nomes, telefones e e-mails de pessoas. Esses dados não devem ir para um repositório público.

## Coleções do banco do painel

`config/geral`, `abordagens`, `respostas`, `vagas`, `pendencias`, `exclusoes`, `execucoes`, `placar`, `regras`, `chat`. Os campos estão descritos na seção 0 da Skill do robô.
