# 🤖 MCP — exposer le domain à un agent LLM

Le module `adapters-in-mcp` est un **troisième adaptateur primaire** (après REST et les listeners). Il publie le domaine sous forme de serveur
[MCP — Model Context Protocol](https://modelcontextprotocol.io), afin qu'un assistant IA puisse consulter les clients et les comptes.

[[Home]] > MCP

---

## 💡 Pourquoi c'est dans ce projet

Ajouter une nouvelle « porte d'entrée » est le test ultime d'une architecture hexagonale. Ici :

- **0 ligne modifiée dans `domain`** ;
- 1 nouveau module Maven qui ne dépend que de `domain` ;
- les outils réutilisent les **mêmes services métier** (et donc les mêmes règles de validation) que l'API REST.

```
 Agent LLM ──MCP/JSON-RPC──► adapters-in-mcp ──► ClientsService / ComptesService ──► ClientStorageProvider ──► MongoDB
 Postman   ──HTTP/JSON────► adapters-in-rest ──►        (domain)
```

---

## 🧰 Ce que publie le serveur

Endpoint : **`http://localhost:8080/mcp`** (transport *Streamable HTTP*, avec session `Mcp-Session-Id`).

| Primitive | Nom | Rôle |
|---|---|---|
| **Tool** | `GetAllClients` | liste les clients |
| **Tool** | `GetOneClient` | un client (`identifier`) |
| **Tool** | `GetAllComptes` | comptes d'un client (`clientIdentifier`) |
| **Tool** | `GetOneCompte` | un compte (`clientIdentifier`, `identifier`) |
| **Prompt** | `analyse-client` | workflow guidé d'analyse financière d'un client |

MCP distingue trois primitives : les **Tools** (actions que le modèle peut appeler), les **Resources** (données lisibles) et les **Prompts**
(modèles de conversation). Le projet n'enregistre pas de *Resources* (des handlers existent dans le code mais ne sont pas branchés).

Les outils sont **en lecture seule** : choix volontaire, un agent ne modifie pas des comptes bancaires.

---

## 🔬 Ce qu'il faut retenir du code

```java
@Service @AllArgsConstructor
public class GetAllClientToolHandler implements ToolHandler<EmptyToolArguments> {
    private final ClientsService clientsService;                      // service du domain, jamais un repository

    @Override
    @Tool(name = "GetAllClients", description = "Permet de récupérer tous les clients")
    public Object apply(final EmptyToolArguments arguments) throws ImtException {
        new ConstraintValidatorStep<>().validate(arguments).throwIfInvalid();   // même mécanisme de validation que REST
        return this.clientsService.getAll();
    }
}
```

- `@Tool` (Spring AI) fait de la méthode un outil MCP ; la **description** est lue par le LLM pour décider quand l'appeler : c'est de la
  documentation *destinée à une machine*.
- Ajouter un outil = ajouter une classe `ToolHandler` ; `McpToolsConfiguration` les collecte tous.
- Deux pièges rencontrés (détaillés dans le README du module) :
  1. un prompt déclaré comme bean isolé est **ignoré silencieusement** : Spring AI attend un `List<SyncPromptSpecification>` ;
  2. les paramètres d'un outil sont enveloppés dans `arguments` (`{"arguments": {…}}`) à cause du nom du paramètre Java.

---

## ▶️ L'essayer

1. Démarrer MongoDB et l'application ([[Installation]]).
2. Postman → nouvelle requête **MCP** → URL `http://localhost:8080/mcp` → *Load Capabilities*.
3. Créer un client via REST, puis lancer le prompt `analyse-client` avec son UUID, ou appeler les outils.

Mode d'emploi complet (dont `curl`) : fichier `adapters-in-mcp/README.md` dans le dépôt de code.

---

## 🧗 Pistes d'exercice

1. Écrire un test unitaire pour un `ToolHandler` (service mocké).
2. Corriger l'enveloppe `arguments` pour que `GetOneCompte` s'appelle avec `{"clientIdentifier": …, "identifier": …}`.
3. Ajouter un outil `GetClientBalance` (solde total d'un client) : où placer le calcul — dans le tool handler ou dans le domain ? Pourquoi ?
4. Publier une *Resource* (liste des types de compte acceptés) via Spring AI.

---

[[Home]] | [[Architecture]] | [[Regles-Architecture]]
