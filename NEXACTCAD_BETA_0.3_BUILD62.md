# NexactCAD Beta 0.3.0 — Build 62

Release pública do NexactCAD para Windows 10 e 11 x64, certificada pela
reauditoria E02.06-C.

## Destaques

- compatibilidade DXF profissional validada com 20 arquivos externos,
  110.802 entidades e 20/20 round-trips;
- versões históricas AC1009, AC1015, AC1018, AC1021 e AC1024 validadas no
  corpus controlado, com AC1032 no corpus profissional;
- Nexact Converter para DNX ⇄ DXF;
- Compatibility Bridge DWG assistido por conversor escolhido pelo usuário;
- melhorias de desempenho, estabilidade e processamento de conversões.

## Compatibilidade

| Formato | Abrir | Salvar | Estado |
| --- | --- | --- | --- |
| DNX | Sim | Sim | Nativo |
| DXF | Sim | Sim | Compatibilidade certificada no perfil suportado |
| DWG | Assistido | Assistido | Compatibility Bridge Beta |

O fluxo DWG não é nativo nem automático. Consulte a orientação oficial em
<https://www.nexact.com.br/compatibilidade/dwg>.

## Downloads

- Setup EXE: `NexactCAD-Beta-Setup-0.3.0-build62-x64.exe`
- Setup MSI: `NexactCAD-Beta-Setup-0.3.0-build62-x64.msi`
- Portable EXE: `NexactCAD-Beta-Portable-0.3.0-build62-x64.exe`
- Portable ZIP: `NexactCAD-Beta-Portable-0.3.0-build62-x64.zip`

## SHA-256

```text
b65baefbb3c8fe441059a946dd3d77320f6828fa6c4203c495b301652b164ba2  NexactCAD-Beta-Setup-0.3.0-build62-x64.exe
e33c91d8906e6710c304573db4e39fb41b909745cf04912ce0c39e82116b2697  NexactCAD-Beta-Setup-0.3.0-build62-x64.msi
2993711d98898d68285a33edce35927a7ed836f26fd7af0c26c93ecf45721b26  NexactCAD-Beta-Portable-0.3.0-build62-x64.exe
4922da233c90ef308871048ce3633c98a43a52909fac94c02fabdd732b79688c  NexactCAD-Beta-Portable-0.3.0-build62-x64.zip
```

## Limitações conhecidas

Industrial permanece em expansão de corpus. `INSERT`, `HATCH`, `SPLINE`,
`3DSOLID`, tubulação de processo e anotações especializadas estão fora do
perfil certificado atual; isso indica ausência de certificação, não
necessariamente um defeito.

## Assinatura digital

Authenticode está `DEFERRED_BY_POLICY` exclusivamente para esta Beta. O Windows
pode exibir um alerta do SmartScreen. Baixe somente pelos canais oficiais e
confira o SHA-256 antes de executar. Assinatura válida permanece obrigatória
para uma futura versão estável.

## Atualização

O atualizador integrado permanece fail-closed para pacotes sem assinatura
Authenticode válida. Usuários da Beta 0.2.0 devem instalar esta versão
manualmente; as configurações existentes são preservadas pelo instalador.
