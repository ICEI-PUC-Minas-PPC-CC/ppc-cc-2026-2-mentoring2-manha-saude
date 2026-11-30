# Sprint 2

**1)Elaborar a proposta final dos ambientes de teleconsulta**

Cenário 1(sala do médico):<img width="1290" height="900" alt="cenario" src="https://github.com/user-attachments/assets/d74bb7e8-20f5-4a17-b9fc-c3c782dfae6e" />
Cenário 2(Cabine de teleconsulta):<img width="1350" height="1080" alt="planta-final-cabine-ubs" src="https://github.com/user-attachments/assets/fedb96cd-b917-43a6-acc2-188355c29d07" />


**2)Consolidar os recursos e requisitos necessários:**

Levantamento de Equipamentos e Infraestrutura para Teleconsulta

1. Equipamentos já existentes ou confirmados

* Óculos de realidade virtual Meta Quest 3S: R$ 2.699,00.
* Notebook da estação do médico.

⸻

Levantamento de Equipamentos e Infraestrutura para Teleconsulta

1. Equipamentos já existentes ou confirmados

Equipamento	Valor
Óculos Meta Quest 3S	R$ 2.699,00
Notebook da estação do médico	Já disponível

⸻

2. Equipamentos necessários

Cenário 1 – Sala de UBS com realidade virtual

Equipamento	Valor
4 webcams UHD 4K W12s com controle remoto	R$ 1.324,00

Notebook Lenovo ThinkPad T14	R$ 2.399,00

Headset Dell WH3024	R$ 470,00

2 webcams Ugreen 1080p CM678	R$ 360,00

OU câmera 3D Stereolabs ZED 2i	R$ 2.800,00

Subtotal:

Configuração	Valor

Com 2 webcams Ugreen	R$ 4.553,00

Com câmera 3D Stereolabs ZED 2i	R$ 6.993,00

⸻

Cenário 2 – Sala de UBS tradicional

Equipamento	Valor

Smart TV LG 43” NANO 4K	R$ 2.248,00

4 webcams UHD 4K W12s com controle remoto	R$ 1.324,00

Notebook Lenovo ThinkPad T14	R$ 2.399,00

Headset Logitech H390 USB	R$ 270,00

Webcam Ugreen 1080p Full HD CM678	R$ 180,00

Headset Dell WH3024	R$ 470,00

TOTAL	R$ 6.891,00

⸻

3. Acesso à internet

Equipamento	Valor estimado

Repetidor Wi-Fi 4G/5G	R$ 40,00 a R$ 450,00

⸻

4. Pontos a verificar em uma futura implantação

* [ ]	Compatibilidade do notebook disponível com os equipamentos e programas utilizados.
* [ ]	Compatibilidade dos óculos Meta Quest 3S com a proposta de teleconsulta.
* [ ]	Definição entre utilizar duas webcams Ugreen ou a câmera 3D Stereolabs ZED 2i.
* [ ]	Possibilidade de utilizar e controlar as quatro câmeras durante a consulta.
* [ ]	Qualidade e estabilidade da conexão com a internet.
* [ ]	Definição da plataforma de videochamada.
* [ ]	Confirmação dos preços dos equipamentos com os fornecedores.
* [ ]	Verificação da estrutura física da UBS e da sala destinada ao médico.
* [ ]	Identificação da necessidade de equipamentos complementares para garantir a qualidade do atendimento.

⸻

5. Considerações finais

Foram levantados dois cenários possíveis para a estruturação do ambiente de teleconsulta: um utilizando realidade virtual e outro mantendo uma configuração tradicional para a sala da UBS.

Os valores apresentados são estimativas iniciais e deverão ser confirmados com os fornecedores. A implantação dependerá de testes de compatibilidade, conectividade e funcionamento dos equipamentos.



**3)Consolidar o fluxo proposto para a teleconsulta:**
<img width="1500" height="1691" alt="fluxograma_teleconsulta" src="https://github.com/user-attachments/assets/8b00dbb7-bd30-43da-bda6-5291c63dd07b" />


**4)Elaborar uma síntese da proposta:**

Síntese da Proposta: Cabines de Teleconsulta
Problema
 A PUC Minas de Poços de Caldas oferece consultas médicas gratuitas, mas uma parcela dos pacientes não comparece. A causa principal são as barreiras de deslocamento: a distância até o local de atendimento, a falta de transporte e a falta de condições financeiras para custear o trajeto. Mesmo com a consulta sendo gratuita, a localização das clínicas pesa na decisão de comparecer. Com isso, o paciente perde o acompanhamento médico necessário e a instituição deixa horários e recursos ociosos.
 O problema foi apresentado pelo prof. Fabiano, responsável pela tecnologia do curso de Medicina, em reunião realizada em 28 de agosto de 2026. Ele propôs o uso de cabines de teleconsulta como alternativa para reduzir as faltas. A iniciativa está alinhada aos ODS 3 (saúde e bem-estar) [4] e 10 (redução das desigualdades) [5] da Agenda 2030.
Levantamento

 Em Poços de Caldas, o município conta com 39 Unidades Básicas de Saúde. Segundo a Secretaria Municipal de Saúde, entre janeiro e agosto de 2025 foram agendadas 93.725 consultas na rede pública, das quais 71.784 foram realizadas, o que representa um absenteísmo de 23,41%, ou seja, quase uma em cada quatro consultas não ocorreu por ausência do paciente [1].
A literatura reforça que o deslocamento e o custo estão entre os fatores associados às faltas. Segundo Syed, Gerber e Sharp, as barreiras de transporte levam ao reagendamento ou à perda de consultas e ao atraso no atendimento, afetando entre 3% e 67% da população amostrada nos Estados Unidos [2]. 
 No Brasil, uma revisão integrativa publicada na Revista da Escola de Enfermagem da USP aponta que 29% das faltas estão relacionadas a dificuldades com transporte e 16,3% a problemas financeiros [3]. Esses percentuais não explicam sozinhos as faltas em Poços de Caldas, mas indicam que tais barreiras existem e podem estar presentes no contexto local.
O público-alvo são pacientes atendidos pelo SUS, especialmente os vinculados a hospitais universitários como a PUC, com perfis variados de idade, renda e alfabetização digital. Eles enfrentam barreiras recorrentes de transporte, condição financeira e dificuldade com o uso de tecnologias. Os profissionais de saúde (médicos, enfermeiros e equipe administrativa) também fazem parte desse público, pois a adesão deles à ferramenta é igualmente importante.

 Por fim, o levantamento técnico do projeto prevê cinco frentes: os requisitos do espaço físico da cabine (dimensões mínimas, ventilação, iluminação e acessibilidade), formando um modelo replicável nas UBSs; os requisitos mínimos de hardware; a medição do consumo de banda de uma teleconsulta, usando o e-SUS APS como cenário de teste, para estimar a infraestrutura de rede mínima em cada unidade; as simulações das teleconsultas, tanto no cenário médico quanto no cenário do paciente; e o levantamento de softwares disponíveis para fins de teleconsulta.
 
Orientações dos especialistas
 Durante o desenvolvimento do projeto, o grupo recebeu orientações que influenciaram diretamente a proposta dos ambientes.
O professor Fabiano orientou que o grupo desse prioridade à qualidade da imagem na sala do paciente, já que é por meio dela que o médico realiza a avaliação à distância. Recomendou o uso de câmeras de melhor qualidade, com recurso de zoom, em quantidade mínima de quatro, para que o médico consiga observar com detalhe diferentes regiões do paciente, como feridas e outras lesões. 
 O professor também ressaltou a importância de uma boa iluminação na sala, necessária para que o vídeo tenha qualidade suficiente para o atendimento. Em atendimento a essa orientação, a planta final da cabine prevê quatro câmeras com zoom, em posições frontal, diagonais e geral. Na apresentação final, realizada em 27/11 às 9h30, ele avaliou o trabalho como bom e reforçou que o foco deve ser a cabine da UBS, já que os equipamentos da sala do médico na PUC já são adequados.
 A professora de Arquitetura auxiliou o grupo na elaboração da planta final da cabine da UBS, orientando a organização e a montagem da sala. Entre as orientações, solicitou a inclusão do multifuncional na mesa de apoio e indicou a utilização de painel de LED de 4000K no teto, combinado com janela com persiana regulável para o controle da luz. Também orientou a adoção de soluções voltadas à privacidade e ao conforto, como paredes de drywall até o teto com lã de rocha e piso em porcelanato sem soleira, além de elementos de acessibilidade, como o módulo para cadeira de rodas e o espaço de giro para observação da marcha.
Propostas dos ambientes
 A proposta final prevê dois ambientes. O primeiro é a sala do médico, na PUC, que já dispõe de equipamentos adequados e para a qual foram levantadas duas configurações: uma com realidade virtual, usando óculos Meta Quest 3S, e outra tradicional, com TV e webcams. O segundo é a cabine de teleconsulta, instalada na UBS, onde o paciente é atendido, com as quatro câmeras com zoom, a iluminação controlada, a mesa de apoio com multifuncional e os elementos de privacidade e acessibilidade descritos acima. O fluxo da teleconsulta foi consolidado em fluxograma, e a sala atualizada foi publicada como protótipo digital.
Recursos necessários

Os valores abaixo são estimativas iniciais e ainda precisam ser confirmados com fornecedores.
Já estão disponíveis ou confirmados os óculos Meta Quest 3S (R$ 2.699,00) e o notebook da estação do médico.
A configuração com realidade virtual inclui 4 webcams UHD 4K W12s com controle remoto (R$ 1.324,00), notebook Lenovo ThinkPad T14 (R$ 2.399,00) e headset Dell WH3024 (R$ 470,00). Para a captação de imagem, há duas opções: 2 webcams Ugreen 1080p CM678 (R$ 360,00), totalizando R$ 4.553,00, ou a câmera 3D Stereolabs ZED 2i (R$ 2.800,00), totalizando R$ 6.993,00.
A configuração tradicional inclui Smart TV LG 43" NANO 4K (R$ 2.248,00), 4 webcams UHD 4K W12s (R$ 1.324,00), notebook Lenovo ThinkPad T14 (R$ 2.399,00), headset Logitech H390 USB (R$ 270,00), webcam Ugreen 1080p CM678 (R$ 180,00) e headset Dell WH3024 (R$ 470,00), totalizando R$ 6.891,00.
Para o acesso à internet, foi estimado um repetidor Wi-Fi 4G/5G, entre R$ 40,00 e R$ 450,00. Os totais acima não incluem o Meta Quest 3S nem o repetidor.
Limitações e pontos que dependem de análise
Os valores são estimativas, e a implantação depende de testes de compatibilidade, conectividade e funcionamento dos equipamentos. Antes de uma possível implantação, ainda é preciso verificar:
a compatibilidade do notebook disponível com os equipamentos e programas utilizados;
a compatibilidade dos óculos Meta Quest 3S com a teleconsulta;
a escolha entre as duas webcams Ugreen e a câmera 3D ZED 2i;
a possibilidade de usar e controlar as quatro câmeras durante a consulta e se as webcams previstas atendem ao zoom recomendado pelo prof. Fabiano;
a qualidade e a estabilidade da conexão com a internet;
a definição da plataforma de videochamada;
a estrutura física da UBS e da sala destinada ao médico;
a necessidade de equipamentos complementares para garantir a qualidade do atendimento.


Referências
[1] PREFEITURA DE POÇOS DE CALDAS. Secretaria Municipal de Saúde. Faltas em consultas e exames preocupam: Saúde reforça o alerta à população sobre o alto índice de absenteísmo. Publicado em 13 nov. 2025. Disponível em: https://pocosdecaldas.mg.gov.br/noticias/faltas-em-consultas-e-exames-preocupam-saude-reforca-o-alerta-a-populacao-sobre-o-alto-indice-de-absenteismo/
[2] SYED ST, GERBER BS, SHARP LK. Traveling towards disease: transportation barriers to health care access. J Community Health. 2013 Oct;38(5):976-93. doi: 10.1007/s10900-013-9681-1. PMID: 23543372; PMCID: PMC4265215. Disponível em: https://pmc.ncbi.nlm.nih.gov/articles/PMC4265215/. Acesso em: 02 set. 2026.
[3] BAPTISTA SCPD, JULIANI CMCM, LIMA SGS, MARTIN LB, SILVA KAB, CIRNE MR. Patient absenteeism in outpatient consultations: an integrative literature review. Rev Esc Enferm USP. 2021;55:e20200380. doi: https://doi.org/10.1590/1980-220X-REEUSP-2020-0380. Acesso em: 02 set. 2026.
[4] ORGANIZAÇÃO DAS NAÇÕES UNIDAS (ONU). Objetivo de Desenvolvimento Sustentável 3 – Saúde e Bem-Estar. Agenda 2030 para o Desenvolvimento Sustentável. Disponível em: https://brasil.un.org/pt-br/sdgs/3. Acesso em: 02 set. 2026.
[5] ORGANIZAÇÃO DAS NAÇÕES UNIDAS (ONU). Objetivo de Desenvolvimento Sustentável 10 – Redução das Desigualdades. Agenda 2030 para o Desenvolvimento Sustentável. Disponível em: https://brasil.un.org/pt-br/sdgs/10. Acesso em: 02 set. 2026.



**5)Apresentar a proposta final ao professor Fabiano:**

 Reunião realizada na sexta-feira, dia 27/11, às 9h30, com as alunas Nadya, Amanda, Ana Letícia e Lana, e com o comparecimento do professor Udo.
 Foi feita a apresentação ao professor Fabiano sobre o projeto, desde a cabine até os materiais de hardware, software e o atendimento. Ele disse que o trabalho está bom e sugeriu colocar quatro câmeras com zoom na sala da cabine na UBS, para que o médico consiga diagnosticar melhor o paciente. A ideia é focar mais nessa parte, já que os equipamentos da sala do médico na PUC já estão adequados.

 Sala atualizada:

 https://claude.ai/artifact/PDcXvqbjdtUSkQ1S6u1KCy

 
 **6) Organizar os registros finais do projeto:**
 
 Slide feito Upload.
 
 Documento de recursos atualizado.
 
 Fotos da Reunião.

 
 <img width="4000" height="3000" alt="20261127_093526" src="https://github.com/user-attachments/assets/85302f3e-9666-4dfb-8c47-3d2622544252" />


 <img width="4000" height="3000" alt="20261127_093553" src="https://github.com/user-attachments/assets/a03516a7-3b51-4f60-bf84-b93b69bc471c" />

<img width="4000" height="3000" alt="20261127_095434" src="https://github.com/user-attachments/assets/917d7b64-ef86-4a04-82e5-28a9a3d50d50" />




 

 
  
