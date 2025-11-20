Global Solution A3: Cursos de Requalificação
Objetivo
Aplicar conceitos de Widgets, Provider e SQLite para construir uma
interface funcional alinhada ao tema Futuro do Trabalho. Praticar código
limpo, organização de estado e persistência local
Contexto
Com a rápida transformação digital e a automação de diversas profissões, a
requalificação (reskilling) tornou-se essencial para manter trabalhadores
competitivos. Empresas e instituições utilizam sistemas internos para
registrar cursos importantes para capacitação contínua.
Você deve criar um módulo chamado ReskillHub, capaz de registrar cursos
relevantes para o desenvolvimento profissional e exibi-los de forma
organizada. Os dados devem permanecer armazenados localmente para
consulta futura.
Desenvolva um aplicativo Flutter que:
● Cadastre cursos Cada curso deve ter: • Nome • Área (ex.: IA, Robótica,
Sustentabilidade) • Carga horária
● Armazene tudo em SQLite Criar a tabela courses com: • id • nome •
area • carga
● Utilize Provider para gerenciar o estado O Provider deve: • Carregar
cursos ao iniciar • Adicionar novos cursos • Excluir cursos • Atualizar
a tela usando notifyListeners()
● Exiba os dados na Home A tela principal deve conter: • Lista de
cursos cadastrados • Card com nome e área • Ícone para deletar •
Botão + para abrir a tela de cadastro
● Widgets obrigatórios • ListView • TextFormField • ElevatedButton •
Text • Column/Row
Extra
Explique: Qual a diferença entre Provider e StatefulWidget no
gerenciamento de estado?
