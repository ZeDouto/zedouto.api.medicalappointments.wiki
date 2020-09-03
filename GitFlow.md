# Git Flow

O GitFlow para esse projeto contempla as seguintes branches:
- **Master:** Branch principal, onde estará o código de produção (nela/dela não será criado nada)
- **Dev:** Branch que terá praticamente o mesmo código de produção (master). Dela que será criada as alterações (branches de feature, fix, refactor) para passar por pull request e code review antes de ir para a branch master
- **Feature:** Essa branch será criada para novas implementações no projeto. 
- **Fix:** Essa branch será criada para ajustar problemas no projeto
- **Refactor:** Essa branch será criada para ajustar o código (trazer melhorias),

**_Tentar manter o padrão [kebab-case](https://medium.com/better-programming/string-case-styles-camel-pascal-snake-and-kebab-case-981407998841) para a criação das branches, onde os espaços são substituídos por traço (-) e tudo é escrito em minúsculo
Por exemplo: feature/cadastrar-usuario | fix/regra-validar-medico_**

Nas branches **dev** e **master** existem restrições, onde em ambas não pode haver merge sem solicitação de pull request (ou seja, não pode ter pushes diretos e nem merges diretos na branch) e o pull request terá de passar por code review.

Essa é a exemplificação do gitflow:

```mermaid
graph TD
	A[Christmas] -->|Get money| B(Go shopping)
	B --> C{Let me think}
	C -->|One| D[Laptop]
	C -->|Two| E[iPhone]
	C -->|Three| F[fa:fa-car Car]
```