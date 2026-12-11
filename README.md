# SIGPEC-PRO TESTE

Ambiente de validação. Use apenas dados fictícios. Banco IndexedDB e cache exclusivos. Não limpe os dados do domínio compartilhado.

# SIGPEC-PRO — Gestão Pecuária

Aplicativo PWA para gestão de matrizes, nascimentos e acompanhamento individual do rebanho bovino de corte.

## Funcionalidades disponíveis nesta versão
- Cadastro de matrizes com número, apelido e rebanho/lote.
- Registro de nascimentos vinculados à matriz e preservação do histórico reprodutivo.
- Sugestão de identificação: número integral da matriz + dois últimos dígitos do ano (ex.: matriz 100 em 2026 = 10026; matriz 2935 = 293526).
- Identificação de partos gemelares com sufixos -1 e -2.
- Cálculo automático da idade e classificação etária: bezerros até 8 meses completos; recria de 9 a 18 meses completos; engorda acima de 18 meses.
- Painel de categorias com contagem por sexo e filtros por categoria/sexo.
- Ficha individual do animal, status/fase produtiva e histórico de movimentações.
- Registro de pesagens, variação de peso e GMD entre pesagens consecutivas.
- Armazenamento local IndexedDB, funcionamento offline após carregamento e backup JSON.

## Regras de dados
- Categoria etária é calculada pela data de nascimento; fase/status produtivo é alterado pelo manejo e mantido separadamente.
- Comercialização, óbito ou transferência retiram o animal do estoque ativo, mas preservam seu nascimento e histórico.
- O histórico dos partos permanece vinculado à matriz.
- A identificação automática é uma sugestão; confira a identificação física do animal antes de confirmar o registro.

## Limitações importantes
- Os dados permanecem somente no aparelho em que foram lançados; ainda não há login, perfis ou sincronização entre dispositivos.
- O sistema não substitui a conferência dos brincos/identificações físicas.
- Faça backup JSON antes de atualizações, importações ou troca de aparelho.
- A restauração 1.4 exige banco vazio, verifica o arquivo antes da gravação e usa uma transação única. Backups antigos sem origem exigem confirmação; backups identificados de outro ambiente são recusados. Registros históricos de arquivos v1 com inconsistências cadastrais são preservados mediante aviso.

## Como testar
1. Faça backup dos dados existentes antes de atualizar.
2. Abra o endereço HTTPS do aplicativo e aguarde a atualização do PWA.
3. Teste cadastros de matriz, nascimento simples e gemelar, filtros e ficha individual.
4. Registre ao menos duas pesagens em datas diferentes para conferir ganho e GMD.
5. Exporte um backup e valide se contém matrizes, nascimentos, pesagens e movimentações.

## Estrutura
- `index.html`: interface.
- `styles.css`: aparência responsiva.
- `app.js`: regras, consultas e banco local.
- `sw.js`: cache offline.
- `manifest.webmanifest`: instalação PWA.
- `icon.svg`: ícone.

## Versão 1.4
- Idade calculada por datas civis, com aniversário ajustado ao último dia do mês quando necessário.
- Backup consistente em transação de leitura, origem identificada, restauração sem sobrescrita em banco vazio.
- Mantido banco de testes versão 2; migração física da versão oficial ainda requer teste separado.

## Versão 1.5
- Retificação de nascimentos pela lista e ficha, com motivo e histórico incorporado ao registro; ID interno preservado.
- Cancelamento lógico, excluído dos indicadores, com consulta histórica. Não permite editar registros cancelados.
- A data do evento inicial é corrigida junto com a data de nascimento; pesagens e demais movimentações não são alteradas. Conflitos cronológicos são bloqueados.
- Tipo de nascimento anterior não registrado: inferência apenas pelos sufixos -1/-2; demais ficam não informados até retificação. Alteração simultânea de dois gêmeos ainda não disponível.
- Backup versão estrutural 2 preserva campos de auditoria e cancelamento. Não restaurar backup 1.5 em aplicativo anterior.

## Teste 1.6
IndexedDB v3: lots, lotMoves, health. Cadastro virtual dos lotes históricos e quatro sugestões; preserva nomes originais até operação explícita. Backup v3 e leitura v1/v2; novos bancos vazios continuam restauráveis. Transferência e sanidade em grupo atômicas. Indicador comercial: bezerros acima de sete meses civis, por sexo; não equivale a liberação sanitária. Sanidade: registro de eventos, sem prescrição. Testar antes de publicar. Laboratório anterior permanece como referência v1.5.
