# Modèle documentaire

## Versions

Topaze Scenari 4.1 - v1.4.017
SVN : [Sources trouvées pour v1.4.017](http://scenari-platform.org/svn/topaze/branches/1.4-sc41/) - dernière mise à jour début 2016
[Lien vers la question sur forum Scenari](https://forums.scenari.org/t/scenaribuilder-creer-des-balises-dont-la-representation-depend-dune-variable-topaze/2673/4)


----------
# Dialogues


![](https://d2mxuefqeaa7sj.cloudfront.net/s_7C0E38DD46DA392C287F2A54F579A54EDC34E34A8217B0AFFC0AA96FACF33AEE_1541783274219_image.png)


Création d’un model dialogue dans academic/model/Dialogue/*
Ce modèle est utilisé au même niveau que les balises pédagogiques.

![](https://d2mxuefqeaa7sj.cloudfront.net/s_7C0E38DD46DA392C287F2A54F579A54EDC34E34A8217B0AFFC0AA96FACF33AEE_1541783484497_image.png)


Les transfs sont dans academic/gen/_web/transfs, et il faut rajouter le transflist dans Topaze.wspdef > caseWeb.generator > academic.transflist 
Les transformer lists sont en vrac en haut de fichier.

Chaque type de bloc, gauche ou droite, à son propre uiwidget pour gérer l’ordonnancement des éléments HTML (dans academic/gen/_web/widg/util)

Le style associé aux éléments html personnage (_ti, _co) sont à la fin du *transf.css* du modèle, situé dans case/gen/progress/web/caseWeb.skin.doss


----------
# Thème

Remplacement du thème par défaut dans case/gen/progress/web/caseWeb.skin.doss.

![](https://d2mxuefqeaa7sj.cloudfront.net/s_7C0E38DD46DA392C287F2A54F579A54EDC34E34A8217B0AFFC0AA96FACF33AEE_1541783933396_Demo_topaze.png)


Plus de position absolute pour les différentes barres, layout normal. Etapes en bas, barre de navigation.

**Corrections bugs**
Suppression du redimensionnement des maps html en fonction de la taille de la fenetre.
Dans resizeMgr.js (case/gen/_web/wdt/util/resizer/resizerMgr.doss/resizeMgr.js), environ lignes 79 et 112, commenter les deux lignes de réaffectation des variables vCo*.


    // MAEN - Suppression du redimensionnement par rapport aux marges du tplCo avec le tplMain (ne marche que pour la position absolue)
    // vCoWidth = vCoWidth - (scCoLib.toInt(pCo.offsetLeft) + scCoLib.toInt(pCo.offsetRight));
    // vCoHeight = vCoHeight - (scCoLib.toInt(pCo.offsetTop) + scCoLib.toInt(pCo.offsetBottom) + scCoLib.toInt(pOpts.zneTop));


-----

# Analytics

Pour avoir un code Google Analytics universel (de forme UA-XXXXXXXX-X) sur toutes les pages, qui n'est pas activé en local (pour ne pas polluer la propriété avec des données de développement), voici un tutoriel pour ajouter un champ dans le .case, à faire dans la dérivation de votre modèle Topaze (cette démarche est adaptable pour Opale également, remplacer juste les xpath et les modèles roots utilisés).


---

Etape 1 : champ méta dans le modèle root
--

**caseM.model** 

        <sm:field code="codeAnalytics" name="￼;Code Google Analytics￼" occurrence="zeroOrOne" family="property">
    		<sm:help quickHelp="￼;Ajoutez un code de tracking sur toutes les pages de votre ressource (Identifiant de suivi, de forme UA-**********-*)￼"/>
    		<sm:string/>
    	</sm:field>


Etape 2 : transf (de type compositionXhtmlTransf) sur l'axis *@codeAnalytics*.
--

On utilise les xpath *opa:caseM/sp:codeAnalytics*, qui permet de récupérer la valeur du champ *codeAnalytics* déclaré dans *caseM.model*.
A noter : le script d'analytics ne sera inclus que s'il est renseigné ; de plus, on bloque l'appel au tracker si on est en local (souvent 127.0.0.1, mais peut-être localhost, ou un nom de domaine en .local dans mon cas)

**case@codeAnalytics.transf**

    <sm:compositionXhtmlTransf xmlns:sc="http://www.utc.fr/ics/scenari/v3/core" xmlns:sm="http://www.utc.fr/ics/scenari/v3/modeling">
    	<sm:model sc:refUri="/case/model/case.model"/>
    	<sm:axis code="codeAnalytics"/>
    	<sm:content format="xhtml">
    		<sm:choose>
    			<sm:when xpath="opa:caseM/sp:codeAnalytics!=''">
    				<!--<comment xmlns="scenari.eu:comment:1.0" type="thread"><comment creationTime="1551288814451" updateTime="1554284594122">Inclusion du script s'il y a un code de tracking renseigné</comment></comment>-->
    				<sm:WFreeBlock>
    					<script xmlns="http://www.w3.org/1999/xhtml">
    						<addAttribute name="async"></addAttribute>
    						<addAttribute name="src">https://www.googletagmanager.com/gtag/js?id=<sm:dynamicString>
    								<sm:freeSelect xpath="opa:caseM/sp:codeAnalytics"/>
    							</sm:dynamicString></addAttribute>
    					</script>
    				</sm:WFreeBlock>
    			</sm:when>
    		</sm:choose>
    	</sm:content>
    </sm:compositionXhtmlTransf>


Etape 3 : transf rajouté à *case.transflist*
--
Etape 4 : templates
--

L'exemple le plus commun serait dans topaze.uitemplate, pour l'inclure dans toutes les pages (sauf la page d'accueil). Ajouter le code suivant à la fin du *<body>*

**topaze.uitemplate**

		<sm:callRootModel axis="codeAnalytics"/>



