# Mapeamento de Dados Coletados: Plataforma de Eventos Online

A tabela a seguir detalha os tipos de dados que seriam coletados por uma plataforma fictícia de gestão de eventos online, em conformidade com as boas práticas da Lei Geral de Proteção de Dados (LGPD).

| Tipo de Dado | Obrigatório? | Finalidade | Armazenamento |
| :--- | :--- | :--- | :--- |
| **Dados Cadastrais** | | | |
| Nome Completo | Sim | Identificação do usuário na plataforma, emissão de certificados e comunicação. | Banco de dados relacional, criptografado. |
| Endereço de E-mail | Sim | Login, comunicação sobre eventos, notificações e recuperação de senha. | Banco de dados relacional, criptografado. |
| Senha | Sim | Autenticação e segurança da conta do usuário. | Banco de dados com hash e salt, nunca em texto plano. |
| Telefone | Não | Contato opcional para suporte ou informações urgentes sobre eventos. | Banco de dados relacional, criptografado. |
| **Dados de Navegação** | | | |
| Endereço IP | Sim | Segurança (prevenção de fraudes e abusos), análise de tráfego e geolocalização aproximada. | Logs de servidor e ferramentas de análise, com anonimização parcial. |
| Cookies | Sim | Manter a sessão do usuário, personalizar a experiência e coletar estatísticas de uso. | Armazenado no navegador do usuário. |
| Dados de Navegação (páginas visitadas, tempo de permanência) | Sim | Análise de comportamento para melhoria da plataforma e recomendação de eventos. | Ferramentas de análise (ex: Google Analytics), com dados agregados e anonimizados. |
| **Dados de Eventos** | | | |
| Inscrições em Eventos | Sim | Gerenciar a participação do usuário nos eventos e fornecer acesso ao conteúdo. | Banco de dados relacional. |
| Certificados de Participação | Sim | Comprovar a participação e conclusão de eventos. | Armazenado em formato digital (PDF) associado ao perfil do usuário. |
| **Dados de Pagamento** | | | |
| Informações de Cartão de Crédito | Sim (para eventos pagos) | Processamento de pagamentos para inscrições em eventos pagos. | Processado por um gateway de pagamento seguro (ex: Stripe, PagSeguro), não armazenado diretamente na plataforma. Apenas um token de referência é mantido. |
