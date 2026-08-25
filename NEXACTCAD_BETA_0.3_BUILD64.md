# NexactCAD Beta 0.3.0 — Build 64

O Build 64 consolida a Beta 0.3.0, preserva as correções de distribuição do
Build 63 e incorpora exclusivamente o HOTFIX 0.3.0-H01.

## Build 64 — HOTFIX 0.3.0-H01

Corrigido o relatório apresentado após a importação de arquivos DXF complexos.

Melhorias:

- relatório responsivo;
- rolagem vertical;
- cabeçalho e rodapé fixos;
- fechamento por `X`, `Escape` e botão `Fechar`;
- avisos repetidos consolidados por tipo e quantidade;
- resumo antes dos detalhes;
- restauração do foco ao Workspace após fechamento;
- diagnóstico técnico completo preservado internamente.

O hotfix não altera a compatibilidade geométrica DXF, a importação, a
exportação ou o round-trip.

## Build 63 — fechamento da Beta 0.3.0

O Build 63 permanece preservado no histórico com as correções do E02.07-R1:

- associação `.dnx` registrada por usuário como `NexactCAD.DNX`, com ícone e
  comando de abertura corretamente quotado para caminhos com espaços e Unicode;
- abertura por duplo clique validada em nova instância e na instância existente;
- remoção segura da associação na desinstalação;
- Update Center capaz de detectar e notificar Betas não assinadas sem baixar ou
  executar internamente um instalador que não passaria no Authenticode;
- ação explícita `Baixar atualização` direcionada ao download oficial, com
  Release Notes e lembrete, deixando claro que a instalação é manual.

## Compatibilidade consolidada

- DNX permanece como formato nativo, com abertura, salvamento, reabertura,
  checksum, autosave e recuperação;
- DXF profissional validado no perfil 2D suportado com 20 arquivos externos,
  110.802 entidades, governança 20/20 e round-trip 20/20;
- versões históricas AC1009, AC1015, AC1018, AC1021 e AC1024 validadas no
  corpus controlado; AC1032 validado no corpus profissional;
- DWG permanece como **Compatibility Bridge Assistido — Beta**, por conversão
  intermediária externa para/de DXF.

## Componentes do EPIC-02

- Nexact Converter para DNX ⇄ DXF;
- DXF Professional com bulge, True Color, Layers e emissão R12 segura;
- assistente DWG com orientação, detecção/seleção de DXF, relatório,
  cancelamento e tratamento de erros;
- cache, fila, cancelamento e histórico compacto de conversões;
- matriz e índices independentes para corpus profissional, versões históricas,
  DXF moderno e fluxo DWG assistido.

## Política de distribuição

- Authenticode está postergado exclusivamente para esta Beta; nenhuma
  assinatura alternativa foi improvisada;
- todos os artefatos possuem SHA-256 e manifesto verificável;
- o Authenticode continua obrigatório para download e instalação integrados;
- nesta Beta não assinada, o feed opera somente em modo de notificação e
  download manual oficial;
- a versão Stable continuará bloqueada sem Authenticode válido.

Consulte `KNOWN_ISSUES_BETA_0.3.md` antes de validar o candidato.
