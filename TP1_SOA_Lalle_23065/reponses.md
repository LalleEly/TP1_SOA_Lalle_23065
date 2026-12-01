# TP1 – SOAP et WSDL – Réponses

Étudiant : 23065

---

## Partie A – Code-first

### Étape 1

**1. Quelle annotation fait de `EmpruntService` un service web ? Et pour l'erreur du contrat ?**
`@WebService` sur la classe `EmpruntService`. Pour `LivreIndisponibleException`, c'est `@WebFault`
(avec `name` et `targetNamespace`). Il faut aussi qu'elle soit déclarée avec `throws` dans la
méthode `emprunterLivre`, sinon elle n'apparaît pas dans le portType.

**2. Pourquoi un constructeur vide ?**
JAX-WS utilise JAXB pour convertir XML ↔ objets Java. Pour lire un message XML, JAXB doit créer
l'objet par réflexion avec `new Emprunt()` puis remplir les champs. Sans constructeur sans argument
il ne peut pas l'instancier (erreur à la génération du contexte JAXB).

### Étape 2

**1. URL du service, opérations, messages.**
- URL : `http://localhost:8080/bib/EmpruntService` (élément `soap:address` dans `wsdl:service`).
- `emprunterLivre` : entrée `emprunterLivre`, sortie `emprunterLivreResponse`, fault `LivreIndisponibleException` (message du même nom, dont la part `fault` pointe vers l'élément `tns:LivreIndisponible`).
- portType : `EmpruntService` ; binding : `EmpruntPortBinding` ; `soapAction=""` pour les deux opérations.
- `rendreLivre` : entrée `rendreLivre`, sortie `rendreLivreResponse`.

**2. Style / use / version.**
`style="document"`, `use="literal"` (donc document/literal « wrapped »). Le namespace
`http://schemas.xmlsoap.org/wsdl/soap/` est celui de SOAP **1.1** (pour 1.2 ce serait
`.../wsdl/soap12/`).

**3. Types XSD générés.**
`isbn` → `xs:string`, `dateRetour` → `xs:string` (car en Java ce sont des `String`).
La règle de format de l'ISBN **n'apparaît pas** : la regex est seulement dans le code Java,
le contrat ne la dit pas.

**4. Préfixes dans SoapUI ?**
Non. L'élément `<bib:emprunterLivre>` est qualifié (préfixe), mais `<idAdherent>` et `<isbn>`
n'ont pas de préfixe : le schéma généré n'a pas `elementFormDefault="qualified"`, donc les
enfants sont dans l'espace de noms vide.
(Avec 978-1-234-5678-9 le format est valide : la réponse est un `emprunterLivreResponse` normal.)

**5. HTTP, XML, SOAP dans l'onglet Raw ; rôle du WSDL.**
- **HTTP** : la ligne `POST /bib/EmpruntService`, les en-têtes `Content-Type`, `SOAPAction` :
  c'est le transport, il achemine le message.
- **XML** : tout le corps est du XML : c'est la syntaxe/format des données.
- **SOAP** : la structure `Envelope` / `Header` / `Body` et les règles (Fault, mustUnderstand…) :
  c'est le protocole de messagerie.
- **WSDL** : le contrat qui décrit où appeler (service/port), comment emballer (binding), quelles
  opérations (portType) et quelles données (message + types XSD).

### Étape 3

Fichiers : `xml/01-emprunter.xml`, `xml/02-emprunter-12.xml`, `xml/04-rendre-corrige.xml` (message corrigé).

Réponse à 01 : `HTTP/1.1 200 OK` avec `emprunterLivreResponse` contenant
`<emprunt><numero>E-2026-08xx</numero><dateRetour>…</dateRetour></emprunt>`.

**1. Pourquoi POST même pour lire ?**
SOAP envoie une enveloppe XML dans le corps de la requête ; GET n'a pas de corps. Avec SOAP,
HTTP n'est qu'un transport : toutes les opérations passent par POST sur une seule URL, et c'est le
contenu du Body (nom de l'élément) qui dit quelle opération appeler, pas la méthode HTTP.

**2. Le Header `jeton` a-t-il empêché le traitement ?**
Non. Le service ne connaît pas ce bloc, mais comme il n'a pas `mustUnderstand="1"` il est
optionnel : le nœud peut l'ignorer et traiter le Body normalement.

**3. Réponse au message SOAP 1.2 ?**
`HTTP 500` avec un Fault SOAP 1.1 de code `VersionMismatch` (le serveur attendait une enveloppe
dans `http://schemas.xmlsoap.org/soap/envelope/` et a reçu
`http://www.w3.org/2003/05/soap-envelope`). Explication : le binding lu à l'étape 2 est SOAP 1.1
uniquement, le port n'accepte donc pas SOAP 1.2.

**4. Les cinq erreurs du dernier message.**

| # | Erreur | Correction |
|---|--------|-----------|
| 1 | `<soap:envelope>` en minuscule (XML est sensible à la casse ; la fermeture `</soap:Envelope>` ne correspond plus) | `<soap:Envelope>` |
| 2 | namespace `http://supnum.mr/bibliotheque` | `http://supnum.mr/bib` |
| 3 | fermeture `</rendreLivre>` sans préfixe, alors que l'ouverture est `<bib:rendreLivre>` | `</bib:rendreLivre>` |
| 4 | `<soap:Header>` placé après le Body (le Header doit venir avant) | mettre le Header en premier |
| 5 | paramètre `<bib:numero>` : mauvais nom et mauvais préfixe | `<numeroEmprunt>` (sans préfixe) |

Celles qui ne déclenchent pas d'erreur serveur : la 5 (JAXB ignore l'élément inconnu `numero` et
`numeroEmprunt` reste `null`, donc le service répond quand même, la mauvaise donnée passe
silencieusement) et en général la 4 (le moteur lit le flux et retrouve le Body ; c'est invalide
selon la spec mais souvent toléré). Les erreurs 1 et 3 sont des erreurs de XML mal formé : rejetées
par le parseur. L'erreur 2 donne un Fault Client car aucune opération `{…/bibliotheque}rendreLivre`
n'existe (dispatch impossible).

### Étape 4

**1. Cas 1 (ISBN `978-2-10`) et cas 2 (livre déjà emprunté) : faultcode, faultstring, HTTP.**

| Cas | faultcode | faultstring | HTTP |
|-----|-----------|-------------|------|
| 1 | `S:Client` | `ISBN mal formé : 978-2-10` | 500 |
| 2 | `S:Server` | `Livre indisponible` | 500 |

**2. Contenu de `<detail>` (cas 2) et où c'est décrit ?**
```xml
<detail>
  <ns2:LivreIndisponible xmlns:ns2="http://supnum.mr/bib">
    <isbn>978-2-10-074444-4</isbn>
    <retourPrevu>2026-12-02</retourPrevu>
  </ns2:LivreIndisponible>
</detail>
```
Dans le WSDL : `wsdl:fault` dans l'opération du portType, `wsdl:message` `LivreIndisponibleException`
(part `fault` → élément `LivreIndisponible`), `soap:fault` dans le binding, et la structure dans le schéma XSD
(`?xsd=1`).

**3. Code choisi par JAX-WS pour le livre indisponible ?**
`Server`. Par défaut JAX-WS met `Server` pour toute exception applicative. Pour moi ce n'est pas
vraiment une panne du serveur : la requête est bien formée mais ne peut pas être satisfaite. J'aurais
plutôt choisi `Client` (`Sender` en 1.2) : le client doit changer sa demande (autre livre), réessayer à
l'identique échouera de nouveau. `Server` suggère un problème temporaire côté serveur, où réessayer a un sens.

**4. `mustUnderstand="1"` / `"0"`.**
Avec `"1"` : le service ne comprend pas le bloc `jeton`, il doit refuser le message. On reçoit un
Fault `S:MustUnderstand` (HTTP 500), avec le faultstring
`MustUnderstand headers:[{http://supnum.mr/bib}jeton] are not understood`, et l'opération n'est pas
exécutée. Avec `"0"` : le bloc est ignoré et le Body est traité normalement. (Lors de mon test la
réponse était la Fault « Livre indisponible », parce que le test 1 venait d'emprunter ce même ISBN :
cela prouve que le Header n'a pas bloqué le traitement.)

**5. Différences entre ma Fault 1.2 (`xml/03-fault-sender-12.xml`, vérifiée avec `xmllint --noout` : bien formée) et les Faults 1.1.**
- (Le préfixe `S:` vient de l'enveloppe 1.1 générée par Metro.)
- 1.1 : `faultcode`, `faultstring`, `detail` (éléments en minuscules, sans namespace).
  1.2 : `soap:Code/soap:Value`, `soap:Reason/soap:Text`, `soap:Detail` (dans le namespace SOAP).
- Codes : `Client`/`Server` en 1.1, `Sender`/`Receiver` en 1.2.
- `xml:lang` obligatoire sur `soap:Text` en 1.2 (Reason multilingue) ; 1.2 permet aussi
  `Subcode`, `Node`, `Role`.
- Namespace d'enveloppe différent, et content-type `application/soap+xml` en 1.2 (`text/xml` en 1.1).

---

## Partie B – Contract-first

### Étape 5

**1.** Opération : `emprunterLivre`. Message de fault : `LivreIndisponibleFault`
(part `fault`, élément `bib:LivreIndisponible`). SOAPAction : `http://supnum.mr/bib/emprunterLivre`
(dans `soap:operation` du binding).

**2. Signature dans `EmpruntPortType`.**
```java
EmpruntType emprunterLivre(String idAdherent, String isbn) throws LivreIndisponibleFault;
```
(annotée `@WebMethod(action="http://supnum.mr/bib/emprunterLivre")`, `@WebResult`, `@RequestWrapper`…)
Les paramètres sont « dépliés » à partir de l'élément wrapper `emprunterLivre`.

**3. Type Java de `dateRetour`.**
`javax.xml.datatype.XMLGregorianCalendar` (car `xs:date`). En partie A c'était un simple `String`.

**4. Classe d'exception générée.**
`LivreIndisponibleFault`. Son nom vient du nom du `wsdl:message` (`LivreIndisponibleFault`), pas du
nom du `wsdl:fault` ni de l'élément. L'élément `LivreIndisponible` donne la classe de données
`LivreIndisponible`, renvoyée par `getFaultInfo()`.

### Étape 6

**1. WSDL publié = celui fourni ?**
Oui, grâce à `wsdlLocation` Metro publie mon WSDL (seule l'adresse `soap:address` peut être
adaptée). Il contient le motif `97[89]-\d-\d{2,5}-\d{2,6}-\d` dans `IsbnType` et le type `xs:date`.
Il n'a que `emprunterLivre` (pas `rendreLivre`).

**2. A-t-on dû modifier `01-emprunter.xml` ?**
Oui. Le schéma a `elementFormDefault="qualified"` : `idAdherent` et `isbn` doivent avoir le préfixe
`bib:`. J'ai donc fait une copie modifiée : `xml/05-emprunter-contractfirst.xml`. Sinon ils sont dans le mauvais namespace,
JAXB les ignore, `isbn` vaut `null` et `isbn.equals(...)` provoque une NullPointerException, donc
un Fault Server. On envoie aussi la SOAPAction du contrat (`http://supnum.mr/bib/emprunterLivre`).

**3. ISBN `978-2-10` avec et sans `@SchemaValidation`.**
Sans : **non refusé** (JAXB ne vérifie pas le `xs:pattern`, et le code n'a pas de test) : on reçoit
un emprunt. Avec : refusé avant d'arriver à la méthode, par un Fault `S:Client` (HTTP 500) dont le
faultstring est du type : `cvc-pattern-valid: Value '978-2-10' is not facet-valid with respect to
pattern '97[89]-\d-\d{2,5}-\d{2,6}-\d' for type 'IsbnType'`.

**4. Sans `wsdlLocation`.**
Metro ne reprend plus mon fichier et regénère le WSDL à partir des annotations de l'interface
(comme en code-first) : le motif de l'ISBN disparaît (simple chaîne), `xs:date` est perdu (type
générique), et les noms (binding, service) sont ceux générés. Le contrat publié n'est plus le contrat voulu.

---

## Conclusion

**1. Deux différences entre le WSDL de A et celui de B.**
- A : `isbn` et `dateRetour` sont des `xs:string`, sans règle ; B : `IsbnType` avec `xs:pattern` et `xs:date`.
- A : paramètres non qualifiés (`<isbn>`) et `soapAction=""` ; B : `elementFormDefault="qualified"`
  (`<bib:isbn>`) et une SOAPAction explicite.

**2. Renommer `dateRetour` dans le code.**
Seul le projet **code-first (A)** voit son contrat changer, puisque le WSDL est généré du code. En B le
WSDL est fixe, le renommage dans le code ne le touche pas (il faudrait modifier le WSDL, donc le faire
volontairement). Risque pour les clients : ils ont été générés avec l'ancien WSDL, ils envoient /
attendent l'ancien nom : valeur `null` silencieuse ou erreur, sans que le code serveur ne dise rien :
rupture de compatibilité.

**3. Quelle approche ?**
- Service **Paiement** (Scolarité .NET, Bibliothèque PHP, portail Node.js) : **contract-first**.
  Plusieurs équipes et langages partagent le contrat, il doit être stable, versionné et validable
  (XSD), et chaque équipe génère son client à partir du même WSDL.
- **Prototype interne de deux jours** : **code-first**, c'est plus rapide, un seul consommateur,
  pas de risque de rupture ; on figera le WSDL si le service passe en production.
