# Extraire des informations d'un Docs dans L'Assistant

{% hint style="info" %}
**Plus besoin de copié/collé le contenu complet dans vos prises de note, l'URL du Docs suffit !**
{% endhint %}

{% columns %}
{% column width="58.333333333333336%" %}
1. **Copier** : le lien du Docs dont vous souhaitez traiter les informations
2. **Vérifier** : que vous avez bien les conditions d’accès du Docs
3. **Source** : accéder aux données en cliquant sur _Afficher les sources_

_**Exemple de prompt**_**&#x20;:**

{% prompt description="Compte-rendu de réunion avec un lien Docs" icon="clipboard-check" %}
```markdown
Fait le compte-rendu de la réunion en te basant sur la transcription présente dans le Docs ci-dessous : [ajoutez le lien Docs]
```
{% endprompt %}
{% endcolumn %}

{% column width="41.666666666666664%" %}
<figure><img src="../../.gitbook/assets/Extraire informations Docs.jpg" alt=""><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

{% hint style="danger" %}
<mark style="color:red;">**Vigilance :**</mark>

* **Vérifiez que vous avez bien accès au document dans Docs.**
* **Les sous-documents ne sont pas encore pris en charge :** seul le document correspondant au lien sera traité.
{% endhint %}
