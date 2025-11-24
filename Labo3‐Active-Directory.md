# introduction :

## les cinq rôles FSMO

### Les roles fsmo sa sert a quoi ?

**FSMO** = **F**lexible **S**ingle **M**aster **O**peration

Définir un role signifie pour un contrôleur de domaine qu'il est capable de "Realiser des taches particuliere au seins de l'annuaire"
### Découverte des 5 roles


| Rôles                                    | Description                                                             |
| ---------------------------------------- | ----------------------------------------------------------------------- |
| Maître d'attribution des noms de domaine | Distribuer des noms de domaine aux contrôleurs de domaine               |
| Contrôleur de schéma                     | Gère la structure de l'annuaire Active Directory au sein de la forêt    |
| Maître RID                               | Il attribut des pools RID aux DC pour générer les SID des futurs objets |
| Maître d'infrastructure                  | Gérer les références entre plusieurs objets                             |
| Emulateur PDC                            | Gestion de l'heure (serveur de temps) et des mots de passe              |
*c'est quoi une forêt ?*

une forêt est un ensemble de domaine active directory qui partage un schéma et une configuration et un catalogue globale
il y a que 2 roles uniques **Domain Naming Master**, **Schema Master**

les 3 autres roles concerne le domaine

*c'est quoi un SID ?* 

SID pour (security identifer) est un identifiant unique attribuer par windows pour un utilisateur, groupe, machine, services.

il permet par exemple si on change le nom d'une machine de conserver c'est droits sur celle-ci

il est aussi important dans la migration de garder le sid pour justement conserver les droits après la migration

le sid est immuable une fois attribuer il ne change jamais
### La gestion des  maîtres d'opération

(finir cela)

---

# Prérequis :


---

## Membres du groupe :

   - DIALLO Alhssanesanée (Mumu) 
   - ARENS Benjamin (Toruke)
   - MAYALA-LUNEKO Loyde (Loyde07)
   - BOUZIANI Rajae (RajaeBou)

---
