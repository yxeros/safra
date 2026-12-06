# Safra — organizador de colheita

Aplicativo local para registrar serviços, estufadas, equipe, pagamentos, trocas de dia e empréstimos do trator.

## Abrir o app

No Windows, abra `Iniciar Safra.bat`. Ele inicia o servidor local e abre `http://localhost:8765`. Deixe a janela do servidor aberta enquanto usa o app. Feche com `Ctrl+C` ao terminar.

O app funciona sem internet. Para o arquivo local salvar automaticamente, use o endereço aberto pelo iniciador; abrir `index.html` diretamente usa só o armazenamento do navegador.

## Armazenamento

Cada alteração é gravada automaticamente em `%LOCALAPPDATA%\Safra\records.json`, fora da pasta do projeto. Antes de substituir o arquivo, o servidor guarda uma cópia da versão anterior em `%LOCALAPPDATA%\Safra\backups` e mantém as dez versões mais recentes. IndexedDB e localStorage também servem como cópias locais auxiliares. A tela de backup continua disponível para exportar uma cópia externa quando você quiser.

O arquivo fica neste computador; o endereço local não sincroniza registros com celular ou outros aparelhos. Para uso diário não é preciso importar nem exportar o backup.

## Acesso pela web

Se publicado no GitHub Pages, o app também pode ser aberto pelo navegador ou instalado no celular. Nesse endereço, os registros ficam somente no armazenamento daquele navegador e aparelho; eles não sincronizam com o arquivo local deste computador nem entre aparelhos. Para usar os mesmos dados em outro aparelho, exporte e importe um backup JSON.

## Calendário geral

“Visão geral” reúne no mesmo calendário as colheitas para terceiros, nossa colheita, os serviços da família e os empréstimos do trator. As telas separadas continuam disponíveis para acompanhar cada grupo; ao adicionar pela visão geral, escolha o tipo de registro.

## Regras dos registros

- Dias de trabalho e frações de estufada são somados separadamente. Meio dia vale 0,5 dia; em colheitas e serviços da família, cada camarada também pode ter seu próprio período, pagamento e valor de troca.
- O calendário pessoal mostra serviços para terceiros quando Eros está na equipe. Uma equipe antiga vazia é tratada como registro pessoal e, ao editar, Eros aparece marcado para confirmar.
- Uma estufada da família aparece em “Nossa colheita”; ela também aparece no calendário pessoal quando Eros está na equipe.
- Serviços ligados a uma estufada da família não entram na contagem de estufadas dos patrões.
- Um serviço de terceiro marcado como “Troca de dia” cria crédito para a pessoa responsável. Em um novo trabalho da família, marque “Troca” para registrar quantos dias aquela pessoa devolveu; serviços como desbrota ficam no calendário próprio e fora das colheitas.
- Os registros antigos continuam no saldo com as regras anteriores. Nos novos registros, só os dias marcados como troca são descontados, para que um pagamento em dinheiro não reduza o saldo por engano.
- Na produção da família, Eros, Ivonei/Pai e Silvani não geram pagamento. Pablo começa como troca; outros camaradas com saldo a devolver também recebem essa sugestão. Os demais começam em dinheiro e podem ser marcados como pagos.
- O catálogo de serviços começa com “Desbrota” e pode ser ampliado em Pessoas. Cada perfil individual mostra os dias, pagamentos e trocas ligados àquela pessoa.

## Cobertura atual

Há calendários separados para colheitas e serviços da família, edição e exclusão de lançamentos, equipe com seleção múltipla, período e pagamento por camarada, perfis individuais, tela de saldo e movimentação de trocas por pessoa, contagens por patrão, controle do trator e resumo por safra. Os testes automatizados ficam em `tests/`.
