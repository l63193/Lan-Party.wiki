• RNF01 - Desempenho (Concorrência): O sistema deve suportar pelo menos 500 utilizadores em simultâneo na abertura da venda de bilhetes sem ultrapassar um tempo de resposta de 2 segundos.                                 
	         •  Origem de Requisito de Sistema: Deu origem ao RS02.2 (atualização em tempo real com WebSockets) e exige mecanismos de cache no servidor.

• RNF02 - Segurança (Proteção de Dados): Todos os dados sensíveis dos utilizadores e transações financeiras devem ser encriptados em trânsito (HTTPS) e em repouso (Base de Dados).                                         
	         •  Origem de Requisito de Sistema: Deu origem ao RS01.2 (delegação de pagamentos para um gateway externo seguro).

• RNF03 - Disponibilidade: A plataforma da Lan Party deve manter uma disponibilidade de 99.5% no mês que antecede o evento e durante os dias do evento.

• RNF04 - Usabilidade: A interface do mapa de lugares deve ser totalmente adaptável (responsive) para funcionar corretamente em dispositivos móveis e computadore