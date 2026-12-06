# IA Atlas — motores gratuitos mapeados

Este documento separa software livre de serviços hospedados. O objetivo é manter o fluxo de produção sem depender de APIs pagas obrigatórias.

## Decisão de arquitetura

- APK Android: interface WebView independente, nome IA Atlas.
- GitHub Pages: apenas publicação de interface estática; não é servidor de IA.
- Backend futuro: serviço próprio que receba o assunto, gere roteiro e cenas, chame os motores e devolva o MP4.
- Limite de duração da interface: 180 segundos. O usuário pode escolher menos.
- Formatos: vertical 9:16 e horizontal 16:9.

## Projetos verificados

| Projeto | Uso | Licença verificada no GitHub | Decisão |
|---|---|---|---|
| [Mapcast](https://github.com/21prnv/mapcast) | Mapas animados; exporta MP4, GIF e imagem; aceita 9:16 | MIT | Adotar para cenas geográficas |
| [ComfyUI](https://github.com/Comfy-Org/ComfyUI) | Interface, API e backend modular de geração por difusão | GPL-3.0 | Adotar apenas em servidor/GPU próprio |
| [Kokoro](https://github.com/hexgrad/kokoro) | Texto para fala; README documenta pt-BR (lang_code p) | Apache-2.0 no repositório | Adotar para narração local no servidor |
| [HyperFrames](https://github.com/heygen-com/hyperframes) | HTML/CSS/JS para vídeo determinístico e renderização | Conferir licença e termos da versão usada antes de redistribuir | Avaliar; não tornar dependência obrigatória até validar licença |
| [FFmpeg](https://ffmpeg.org/) | Codificação, mux, mixagem e exportação MP4 | LGPL/GPL conforme configuração de compilação | Adotar build compatível e cumprir avisos/licenças |
| [OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | Orquestração de pipelines de produção audiovisual | AGPL-3.0 | Não copiar/integrar código na primeira versão; referência de arquitetura |

## Custos e limites reais

- Código aberto/gratuito não significa processamento gratuito.
- ComfyUI e Kokoro precisam de CPU/GPU e memória; geração de imagens em velocidade útil exige GPU.
- GitHub Pages não hospeda processos Python/Node persistentes nem renderiza vídeos.
- GitHub Actions pode compilar o APK e executar testes curtos, mas não deve ser usado como servidor permanente de IA ou renderização.
- Mapcast usa dados e imagens de terceiros; observar os créditos de atribuição exigidos pelo projeto e pelos provedores de mapas.
- HyperFrames: o projeto open-source existe, mas o serviço de nuvem possui planos pagos; não usar o serviço pago. Confirmar licença do código antes de distribuir.
- Não armazenar chaves privadas no APK ou em repositório público.

## Pipeline recomendado

1. Roteiro: motor próprio com estrutura de cenas e duração total <= 180 s.
2. Imagens: ComfyUI self-hosted; uma imagem/prompt por cena.
3. Mapas: Mapcast quando a cena pedir geografia.
4. Narração: Kokoro pt-BR.
5. Motion graphics: composição HTML/CSS própria; avaliar HyperFrames após validação de licença.
6. Exportação: FFmpeg.
7. Backend: fila de tarefas, armazenamento temporário, progresso e link de download.
8. APK: apenas interface e controle; o processamento ocorre no servidor.

## Próximos passos técnicos

1. Validar a build Android do módulo video-robot.
2. Provisionar backend gratuito apenas se houver máquina/servidor com recursos disponíveis; não presumir hospedagem GPU grátis e permanente.
3. Implementar adaptadores para Mapcast, Kokoro, ComfyUI e FFmpeg.
4. Testar um vídeo de 30–60 segundos antes de liberar o limite de 180 segundos.
5. Fazer auditoria de licenças, atribuições e segurança antes de publicar o APK.
