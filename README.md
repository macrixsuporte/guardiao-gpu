# Guardião da GPU

O Adrenalin apaga o ajuste da placa de vídeo quando o PC desliga errado. O Guardião guarda o seu ajuste (clock, tensão, memória e curva da ventoinha) e devolve sozinho.

> [!WARNING]
> **Só funciona com placas de vídeo AMD (Radeon).** Tem NVIDIA ou Intel? Use o MSI Afterburner.

**[Baixar o instalador](https://github.com/macrixsuporte/guardiao-gpu/raw/main/Instalar-GuardiaoGPU.exe)** · Windows 10 ou 11 de 64 bits · placa AMD com o AMD Software: Adrenalin Edition

![Painel do Guardião da GPU](painel.png)

*Os perfis da foto são só exemplos. O programa vem sem nenhum.*

## Como usar

1. Abra o instalador. Se o Windows avisar que o app é desconhecido, clique em **Mais informações > Executar assim mesmo**. O aviso aparece porque o programa não tem assinatura digital.
2. No Adrenalin, deixe a placa como você gosta e jogue um pouco para ver se fica estável.
3. No Guardião, clique em **Salvar ajuste atual**.

Já tem um perfil guardado? Clique em **Importar arquivo** e escolha o seu `.perfil` do Guardião ou `.xml` exportado do Adrenalin. **Abrir pasta** mostra onde os seus perfis ficam.

> [!NOTE]
> Cada placa aguenta um ajuste diferente, mesmo sendo do mesmo modelo. Por isso o programa não traz perfil pronto e não aceita perfil de outro modelo.

## Monitor

![Aba Monitor, com mínima, máxima e média de cada leitura](monitor.png)

*As leituras da foto são de exemplo.*

A aba **Monitor** mostra temperatura, clock, consumo, uso e ventoinha com o valor de agora, a mínima, a máxima e a média. Clique em uma linha para ver o gráfico dela, com até 30 minutos.

Ele continua medindo com o painel fechado, então dá para jogar e conferir depois até onde a placa chegou. O botão **Zerar** recomeça a contagem. Só aparecem as leituras que a sua placa informa.

## Funciona na minha placa?

| Placa | Situação |
|---|---|
| RX 6750 XT | Testado na placa de verdade |
| Outras RX 5000 a RX 9000 | Feito para funcionar, testado só em simulação |
| RX 400, RX 500 e Vega | Idem, se o driver ainda aceitar o programa |
| Notebook e vídeo integrado | Só se o Adrenalin liberar o ajuste manual |
| **NVIDIA e Intel** | **Não funciona** |

## O que volta depois de uma queda

A curva da ventoinha volta sempre. Clock e tensão dependem da causa, que o programa lê no histórico do Windows:

| O que aconteceu | O que volta |
|---|---|
| O driver de vídeo travou | Só a ventoinha |
| Queda sem pista, placa parada | Perfil inteiro |
| Queda sem pista, placa em uso | Perfil inteiro na 1ª vez, só a ventoinha na 2ª em 24 h |
| O Adrenalin apagou sem queda | Perfil inteiro |

Dá para trocar esse comportamento por "Perfil inteiro" ou "Só ventoinha" no painel.

## Atualização e privacidade

O programa procura versão nova aqui, confere o arquivo (SHA-256) e instala com o painel fechado e a placa folgada. Dá para desligar em botão direito no escudo > **Atualizar sozinho**. Nada sobre você ou o seu PC é enviado.

Ele não faz overclock sozinho, só devolve o que você salvou. Overclock e redução de tensão são por sua conta e risco. Projeto independente, sem ligação com a AMD.
