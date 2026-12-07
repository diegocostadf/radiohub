## Novidades da 0.4.2
- **Importar CSV ficou tolerante:** aceita potência escrita como "High", "Low", "Alta" ou "Baixa", células de subtom vazias, vírgula decimal e arquivos separados por ponto e vírgula (Excel). O app mostra o que ajustou e quais linhas ficaram de fora, em vez de "No channels found".
- **Assistente de IA mais estável:** pedidos menores para caber no limite grátis do Groq, troca automática de modelo quando o escolhido saiu do ar ou estourou o limite, e mensagens claras para chave recusada, limite atingido e Ollama fechado.
- **Personalizar rádio:** nova tela com as configurações que o driver de cada rádio permite mudar (bipe, squelch, luz, VOX, mensagem ao ligar, estações de FM e outras), com busca. As mudanças vão para o rádio junto com os canais.
- **Ferramentas para os canais:** ordenar por frequência ou nome, juntar, remover repetidos, mesma potência em todos e bloquear a transmissão em aviação e náutico.
- Mensagem clara quando um rádio analógico é usado com um modelo DMR escolhido.

## Novidades da 0.4.1
- Nova tela **Rádios suportados**: os 526 modelos de 59 marcas, com busca, filtro por marca e por tipo (analógico ou DMR). Clique num modelo para começar a programar.

## Novidades da 0.4.0: rádios DMR
- **Suporte a rádios DMR** de AnyTone (AT-D868UV, D878UV, D878UVII, D578UV), TYT (MD-390, MD-UV390, MD-2017), Retevis (RT3S, RT8, RT82, RT84), Radioddity (GD-77, GD-73), Baofeng (RD-5R, DM-1701, DR-1801UV, DM-32UV) e firmwares OpenGD77 / OpenUV380
- Na tabela de canais, os canais DMR ganham **color code, time slot, contato de transmissão e lista de escuta**
- Novas abas para editar **contatos (talkgroups), listas de grupo, zonas e o seu DMR ID**
- Abre e salva codeplugs no formato **.yaml do qdmr**
- O motor do app foi separado em provedores: CHIRP para os mais de 500 rádios analógicos e qdmr para DMR, com o mesmo fluxo de conectar, revisar e gravar
- Backup automático do codeplug antes de cada gravação

**Observação:** nesta versão o DMR funciona no Mac. No Windows os modelos DMR aparecem na lista, mas a gravação chega numa próxima versão. O suporte DMR usa o qdmr (dm3mat.darc.de/qdmr), software livre GPL v3.

## Qual baixar
| Sistema | Arquivo |
|---|---|
| Mac com Apple Silicon (M1 ou mais novo) | RadioHub-mac-arm64.dmg |
| Mac com Intel | RadioHub-mac-x64.dmg |
| Windows 10/11 64 bits | RadioHub-Setup-win-x64.exe |
| Windows 10 32 bits | RadioHub-Setup-win-x86.exe |

Instruções de instalação: https://radiohub.diegocosta.digital/#download

Desenvolvido por Diego Costa · www.diegocosta.digital · Apoio via Pix: pix@diegocosta.digital
