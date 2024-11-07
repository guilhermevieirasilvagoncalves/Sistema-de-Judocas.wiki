# Sistema para Federação Piauiense de Judô
**Versão:** 1.0  
**Data:** 05/12/2009  
**Preparado por:** Aécio Santos e Wandreson Araújo  
**Preparado para:** Federação Piauiense de Judô  

---

## Histórico de Revisões
| Data       | Versão | Autor  | Descrição |
|------------|--------|--------|-----------|
| (Conteúdo do histórico) | | | |

## Aprovação do Documento
| Data       | Versão | Nome               | Informações de Contato |
|------------|--------|--------------------|-------------------------|
| (Conteúdo da aprovação) | | | |

---

## Caso de Uso E1 - Adicionar Aluno
- **Descrição:** Registra dados do aluno no sistema
- **Atores:** 
  - Primário: Secretário
  - Secundário: Aluno, Professor
- **Prioridade:** Alta
- **Risco:** Baixo
- **Pre-condições:**
  - O secretário está com o sistema iniciado na tela principal.
  - A taxa de filiação já foi paga.
- **Trigger:** O Aluno ou Professor solicita ao secretário filiação de Aluno na Federação.
- **Fluxo de Eventos:**
  1. O Aluno ou Professor solicita filiação de um aluno.
  2. O Secretário seleciona a opção “Cadastrar Aluno” no sistema.
  3. O Sistema exibe a tela de cadastro de alunos.
  4. O Aluno ou Professor fornece os dados do aluno.
  5. O Secretário insere os dados no sistema.
  6. O Secretário seleciona a opção “Confirmar Cadastro”.
  7. O Sistema confirma a filiação e fornece o número de filiado.
- **Fluxo Alternativo:** 
  - **6.a** Dados inválidos foram fornecidos.
    - O sistema informa o erro e retorna ao passo 3.
  - **6.b** Dados obrigatórios não foram fornecidos.
    - O sistema solicita os dados e retorna ao passo 3.
- **Pós-condições:** O sistema emite a carteira de filiado.
- **Requisitos não-funcionais:** E1-1. Usabilidade, E1-2. Confiabilidade

---

## Caso de Uso E2 - Buscar Aluno
- **Descrição:** Pesquisa por alunos cadastrados.
- **Ator Primário:** Secretário
- **Prioridade:** Alta
- **Risco:** Baixo
- **Pre-condições:** 
  - Já existem alunos cadastrados no sistema.
  - O secretário sabe dados do aluno a ser buscado.
- **Trigger:** O secretário necessita dos dados de um aluno.
- **Fluxo de Eventos:**
  1. O Secretário seleciona “Pesquisar Aluno” no sistema.
  2. O Sistema exibe a tela de busca.
  3. O Secretário fornece dados sobre o aluno.
  4. O Secretário seleciona “Buscar”.
  5. O sistema retorna uma lista de possíveis alunos.
- **Fluxo Alternativo:** 
  - **4.a** Nenhum aluno encontrado.
    - O sistema informa e retorna ao passo 2.
- **Requisitos não-funcionais:** E1-1. Performance

---

## Caso de Uso E3 – Atualizar Aluno
- **Descrição:** Atualiza dados de um aluno.
- **Atores:** 
  - Primário: Secretário
  - Secundário: Aluno, Professor
- **Prioridade:** Alta
- **Risco:** Baixo
- **Pre-condições:** O Secretário conhece o registro do aluno.
- **Trigger:** Mudança nos dados do Aluno.
- **Fluxo de Eventos:**
  1. Selecionar “Atualizar Aluno”.
  2. Sistema exibe tela de atualização.
  3. Secretário fornece o número de registro.
  4. Sistema exibe dados do Aluno.
  5. Secretário insere novos dados.
  6. Secretário seleciona “Atualizar Dados”.
  7. Sistema confirma atualização.
- **Fluxo Alternativo:** 
  - **6.a** Dados inválidos ou obrigatórios ausentes.
    - O sistema informa e retorna ao passo 3.
- **Requisitos não-funcionais:** E1-1. Usabilidade, E1-2. Confiabilidade

---

## Caso de Uso E4 - Adicionar Professor
- **Descrição:** Registra um professor no sistema.
- **Atores:** 
  - Primário: Secretário
  - Secundário: Professor
- **Prioridade:** Alta
- **Risco:** Baixo
- **Pre-condições:** O sistema está iniciado, e o Professor é autorizado.
- **Trigger:** O Professor solicita cadastro.
- **Fluxo de Eventos:**
  1. O Professor solicita cadastro.
  2. Secretário seleciona “Cadastrar Professor”.
  3. Sistema exibe tela de cadastro de professores.
  4. Verificação se o Professor já é aluno.
  5. Secretário insere dados e confirma.
  6. Sistema confirma e informa o número de filiado.
- **Fluxo Alternativo:** 
  - **7.a** Dados inválidos.
    - Sistema informa erro e retorna ao passo 3.
- **Requisitos não-funcionais:** E1-1. Usabilidade, E1-2. Confiabilidade

---

## Caso de Uso E5 - Buscar Professor
- **Descrição:** Pesquisa por professores.
- **Ator Primário:** Secretário
- **Prioridade:** Alta
- **Risco:** Baixo
- **Pre-condições:** Professores estão cadastrados no sistema.
- **Trigger:** Secretário necessita dados do professor.
- **Fluxo de Eventos:** 
  - Similar ao “Buscar Aluno”, com campos específicos de Professor.
- **Requisitos não-funcionais:** E1-1. Performance

---

## Caso de Uso E6 – Atualizar Professor
- **Descrição:** Atualiza dados de um professor.
- **Atores:** 
  - Primário: Secretário
  - Secundário: Professor
- **Prioridade:** Alta
- **Risco:** Baixo
- **Pre-condições:** Secretário conhece o registro do professor.
- **Trigger:** Mudança nos dados do Professor.
- **Fluxo de Eventos:** Similar ao “Atualizar Aluno”, com campos específicos de Professor.
- **Requisitos não-funcionais:** E1-1. Usabilidade, E1-2. Confiabilidade

---

## Caso de Uso E7 - Adicionar Entidade
- **Descrição:** Registra uma nova entidade.
- **Ator Primário:** Secretário
- **Prioridade:** Alta
- **Risco:** Baixo
- **Pre-condições:** O sistema está iniciado.
- **Trigger:** Nova entidade oferece aulas de judô.
- **Fluxo de Eventos:** Similar ao “Adicionar Aluno” e “Adicionar Professor”.
- **Requisitos não-funcionais:** E1-1. Usabilidade, E1-2. Confiabilidade

---

## Caso de Uso E8 - Buscar Entidade
- **Descrição:** Pesquisa por entidades cadastradas.
- **Ator Primário:** Secretário
- **Prioridade:** Alta
- **Risco:** Baixo
- **Pre-condições:** Entidades estão cadastradas no sistema.
- **Trigger:** Necessidade de dados da entidade.
- **Fluxo de Eventos:** Similar ao “Buscar Aluno” e “Buscar Professor”.
- **Requisitos não-funcionais:** E1-1. Performance

---

## Caso de Uso E9 – Atualizar Entidade
- **Descrição:** Atualiza dados de uma entidade.
- **Ator Primário:** Secretário
- **Prioridade:** Alta
- **Risco:** Baixo
- **Pre-condições:** Sistema iniciado, entidade cadastrada.
- **Trigger:** Mudança nos dados da entidade.
- **Fluxo de Eventos:** Similar ao “Atualizar Aluno” e “Atualizar Professor”.
- **Requisitos não-funcionais:** E1-1. Usabilidade, E1-2. Integridade de Dados
