# Atlas Mobile

Painel web leve, pensado para Android, com calculadora de arbitragem para mercados de 2 e 3 resultados.

## Estado atual

- Interface responsiva com tema escuro, verde-água neon e roxo.
- Calculadora de distribuição proporcional de stakes e margem teórica.
- Manifesto PWA e service worker para instalação e cache básico.
- **Não há coleta automática de odds ativa.** As cinco casas aparecem como fontes planejadas, não como integrações funcionais.
- Não realiza apostas nem acessa contas de usuários.

## Publicação

O workflow em `.github/workflows/pages.yml` tenta publicar o site no GitHub Pages a cada atualização da branch `main`.

No GitHub, abra **Settings → Pages** e selecione **GitHub Actions** como fonte de publicação. A disponibilidade do Pages para repositório privado depende do plano e das configurações da conta. Se a execução falhar por permissão ou elegibilidade, o site não estará publicado.

Depois de uma execução bem-sucedida, o endereço será exibido na aba **Actions** e em **Settings → Pages**.

## Instalar no Android

Abra o endereço publicado no Chrome, use o menu do navegador e escolha **Instalar app** ou **Adicionar à tela inicial** (o texto pode variar).

## Próxima etapa: coleta das casas

Cada fonte precisa ser implementada e validada individualmente. Priorizar APIs oficiais ou feeds públicos permitidos; respeitar termos de uso, limites de requisição e mecanismos de proteção. Sites que exigem login, CAPTCHA ou bloqueiam automação podem não permitir coleta. Não armazenar senhas nem tentar contornar proteções.

A coleta deverá normalizar esporte, evento, mercado, seleção, linha, odd, casa, horário e regras de liquidação antes de comparar. Só comparar mercados equivalentes. A margem deve considerar taxas, limites, arredondamento, odds desatualizadas e risco de anulação.

## Fórmula usada

Para odds decimais equivalentes (o_i), existe arbitragem matemática antes de custos quando:

`sum(1 / o_i) < 1`

Para investimento total (T), a stake em cada resultado é:

`stake_i = T * (1/o_i) / sum(1/o_j)`

Isso não garante lucro realizado: as cotações podem mudar e as casas podem limitar, anular ou liquidar apostas de forma diferente.
