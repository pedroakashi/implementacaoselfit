Oi, Letícia, tudo bem?

Estou desenvolvendo a captura de curvas do IM8 para o Murex Uruguai (Lambda obterdadoscurva) e queria tirar uma dúvida sobre os dados do ambiente de DEV.

A Lambda já está em DEV e funcionando com a curva BRL_BRm0, que retorna pontos na data de 02/12/2026. Porém, ao testar as curvas do escopo do projeto (39 curvas do guia de implementação), encontrei o seguinte:

- As curvas estão cadastradas no cadastrocurvas de DEV (a API retorna tipo e convenção de prazo corretamente);
- O pontoscurvas retorna "Curva não existe ou não possui pontos para o dia solicitado" para todas elas. Testei as datas de 24/11 a 09/12, com e sem filtro_vertices;
- A V_CUI_KLm0_RM01 (8304) retornou erro 500 (Internal Server Error) na data de 02/12.

Por isso, gostaria de confirmar:
1. Os pontos dessas curvas são populados apenas em HOM/PROD, ou deveriam existir também em DEV?
2. Se existirem em DEV, há alguma curva do escopo e data que eu possa usar para teste?
3. Caso não existam, seria possível gerar pontos para 2 ou 3 curvas em DEV, da mesma forma que foi feito com a BRL_BRm0? Sugestão: ITLUP_KLm0_RM01 (6475), CUI_KLm0_RM01 (6453) e USD_KLm0_RM01 (2305).

Se ajudar no rastreio, segue o correlation ID de um dos testes: ea2657e3-f4a5-11f1-8fe4-4b0f1ef44c0f

Obrigado desde já!
