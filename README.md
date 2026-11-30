Qual a diferença entre .atividade.destaque e .atividade .destaque?

.atividade.destaque: seleciona um elemento que possui as duas classes ao mesmo tempo.
.atividade .destaque: seleciona um elemento com a classe destaque que esteja dentro de outro elemento com a classe atividade.

Por que .atividade p alcança nove elementos e .atividade > p alcança seis?

.atividade p seleciona todos os parágrafos (p) que estejam dentro de .atividade, mesmo que estejam dentro de outros elementos.
.atividade > p seleciona somente os parágrafos que são filhos diretos de .atividade.

Qual a diferença entre + e ~? O que os elementos precisam ter em comum?

+ (irmão adjacente): seleciona somente o elemento imediatamente seguinte.
~ (irmãos gerais): seleciona todos os elementos seguintes que sejam irmãos.

Em input:checked + span, qual elemento recebe a formatação?

input:checked identifica um input que está marcado.
+ span seleciona o span que aparece imediatamente depois desse input.

Por que o aviso continua azul mesmo se uma regra .recado com outra cor for movida para o final?

- div.recado possui um seletor de elemento (div) e uma classe (.recado).
- .recado possui apenas uma classe.

Div.recado tem maior especificidade e vence a disputa.