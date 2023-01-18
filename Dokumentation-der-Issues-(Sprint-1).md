## Issue: Team
Dies ist kein offizielles Issue, doch ein Problem, was wir am Anfang hatten, was wir super behoben haben.
Am Anfang des Sprint 0 waren wir stark aufgeteilt in die Designer und in die Techniker.
Als Lösung haben wir uns entschieden, dass jeder etwas von allem macht. Weshalb wir uns zusammen treffen, um den Code zu verstehen und auch versuchen gemeinsam zu schreiben. Dazu teilen wir unsere Aufgabe besser ein.

## Issue: About page
https://github.com/ID-Start-Winter22/Barty/issues/19

Da unsere About Page noch das Standarddesign hatte, haben wir uns dazu entschieden diese an Barty und unser Projekt anzupassen.

## Issue: Spint Review
https://github.com/ID-Start-Winter22/Barty/issues/39

Für dieses Issue hat Julia zusammen mit dem Team alles organisatorisches Besprochen und eine PowerPoint zu den Abgaben im Themenbereich Design erstellt.

## Issue: Iterieren des Chatbots
Das Design bei Barty, war zu detailliert:
- Design wurde versucht zu minimalisieren und mit Farben wurde herumgespielt
- Weitere Namensideen genannt: Haben uns aber für das selber wie davor entschieden
<img src="https://user-images.githubusercontent.com/117378935/206927643-cce8ebca-b6ab-4d80-b1ef-13011b148924.png" height="110">
<img src="https://user-images.githubusercontent.com/117378935/206927642-652d2209-748f-4f4e-86cf-5e1d7496022c.png" height="100">
<img src="https://user-images.githubusercontent.com/117378935/206927858-785df805-27ce-40d0-839f-180496655be0.png" height="100">
<img src="https://user-images.githubusercontent.com/114603874/207986060-2e89b2e6-aa0e-4614-8b6b-587301a4cc80.png" height="100">
<img src="https://user-images.githubusercontent.com/114603874/207986075-d5b85b32-0d27-4b31-aa0b-abf5049fe4c1.png" height="100">
<img src="https://user-images.githubusercontent.com/114603874/207986080-aa999bc5-06e2-46f4-b0cb-78f8dda30683.png" height="100">
<img src="https://user-images.githubusercontent.com/114603874/207986088-37061a02-9140-4713-b61e-e43704eb9b4f.png" height="100">

## Issue: Geschichte zu Barty
https://github.com/ID-Start-Winter22/Barty/issues/25

Barty ist außergewöhnlich und so sollte es auch seine Geschichte sein.
Dazu entschieden wir uns ihn nicht von Anfang an, als einen gesprächigen, von Menschen umringten Typen darzustellen und wickelten es in die Geschichte ein. Er startet sogar als genauer Gegenteil und verwandelt sich weiter zu dem, was er ist, nämlich Barty, als er seine Leidenschaft für das Mixen entdeckte. Dies soll auch andere helfen, die seine Geschichte lesen und macht ihn allgemein viel sympathischer.

## Issue:  Conversation Design Canvas und MVA
https://github.com/ID-Start-Winter22/Barty/issues/27
https://github.com/ID-Start-Winter22/Barty/issues/26


## Issue: Dialog Verlauf
Barty ist sehr gesprächig und kontaktfreudig. Es musste wirken, als ob man mit einem Freund redet
- Verwendung von Umgangssprache
- Reaktionen zu dem Gesagten des Benutzers
- Verwendung von Emojis
- Lockerer Gesprächsaufbau
Das Darstellen des Dialoges fiel uns schwierig, da wir keinen linearen Chatverlauf haben und bei uns sehr viel verschachtelt war
- Verwendung von Voiceflow für die Darstellung
- Text wurde eingegrenzt

## Issue: JSONS mit Cocktails
https://github.com/ID-Start-Winter22/Barty/issues/31

Problem: Die API, die wir implementieren wollten, hatte nicht die wichtigsten Informationen, die wir für unseren Chatbot benötigten. So gab es keine Geschmacksrichtungen und deutsche Übersetzungen für Zutaten und Zubereitung.
Lösung: Deshalb hat Linus vorgeschlagen, dass wir die API nicht verwenden und einen JSON File mit allen wichtigen Informationen schreiben. Diese hat Julia dann erstellt und gab dann die zusätzliche Information noch an. Am nächsten Tag hat Una, die JSONS noch verkürzt und entfernte unnötige Informationen. Unten wird nur ein Beispiel aufgezeigt.
```json
"Banana Milk Shake": {
            "idDrink": "12654",
            "taste1": "cremig",
            "taste2": "s\u00fcß",
            "strDrink": "Banana Milk Shake",
            "strTags": null,
            "strCategory": "Shake",
            "strIBA": null,
            "strAlcoholic": "Non alcoholic",
            "strGlass": "White wine glass",
            "strInstructions": "Blend very well, preferably in a household mixer. Serve in a wine glass, garnish with whipped cream and a piece of banana.",
            "strInstructionsDE": "Sehr gut mischen, vorzugsweise in einem Haushaltsmixer. Im Weinglas servieren, mit Schlagsahne und einem St\u00fcck Banane garnieren.",
            "strInstructionsIT": "Frullate molto bene. Servire in un bicchiere da vino, guarnire con panna montata e un pezzetto di banana.",
            "strDrinkThumb": "https:\/\/www.thecocktaildb.com\/images\/media\/drink\/rtwwsx1472720307.jpg",
            "strIngredient1": "Milk",
            "strIngredient2": "Orange juice",
            "strIngredient3": "Sugar syrup",
            "strIngredient4": "Banana", 
            "strMeasure1": "10 cl cold ",
            "strMeasure2": "4 cl ",
            "strMeasure3": "2 tsp ",
            "strMeasure4": "1\/2 ",
            "strImageSource": null,
            "strImageAttribution": null,
            "strCreativeCommonsConfirmed": "No"
        },
```

## Issue: Stories
Problem: Bei den Stories kam das Problem auf, dass wir viele Stories haben, die aber ähnlich ablaufen. Da zu viele Stories das Projekt verlangsamen, mussten wir uns was ausdenken
Lösung: Wir haben noch keine endgültige Lösung gefunden und werden versuchen unseren Code bei Sprint 2 zu verbessern. Momentan hat Tatjana versucht diese Stories noch getrennt aufzuschreiben und hat es mit Checkpoints versucht zu verkürzen. Im weiteren Verlauf schaut es sich Tatjana mit Linus genauer an.
```yml
- story: random-recipe
  steps:
  - checkpoint: beggining_checkpoint
  - intent: random_cocktail
  - action: utter_ask_for_affirmation
  - intent: yess
  - action: utter_random_recipe
  - action: action_random_recipe
  - action: utter_goodbye
```

## Issue: Dialoge des Chatbots
Die Dialoge, die Barty ausspucken sollte, hat Tatjana bei der Domain aufgeschrieben.
```yml
utter_random_recipe:
- "Okay. Also mach dich bereit. \n
  Dein Rezept laut wie folgt:"

utter_get_cocktail_name:
- text: "Oho, da weiß woll jemand, was er will. \n
        Na dann, sag was du möchtest."
```
## Issue: NLU
Die verschiedenen Varianten hat Tatjana in nlu.yml eingetragen. Um herauszufinden, was man eingeben konnte, hat sie mit den Dialogen, die sie davor bei Voiceflow erstellte auch einen kleinen Demo-Chatbot auf der Seite trainiert und gab diesen in die Hand unserer Kommilitonen, um herauszufinden, was sie häufig eingaben und übernahm diese.
```yml
- intent: with
  examples: |
  - Saufen
  - Alkohol
  - Ich will mit Alkohol
  - Viel Alkohol
  - Immer doch
  - Je mehr desto besser
  - Gib mir mit alkohol
  - Mit natürlich 
  - Ich hätte gerne einen Cocktail mit Alkohol
  - Ich will mit Alkohol
  - Gib mir es mit Alkohol
  - Ich saufe gerne
  - Ich trinke nichts ohne Alkohol  
```

## Issue: Actions
Bei den Actions gab es mehrere Probleme:
1. Mussten wir nach einem bestimmten Cocktail filtern
Um dies zu machen, verwandelte Una die JSONS in ein Dictionary, um die dann zu filtrieren.
```python
from typing import Any, Dict, Text, List 
import json 
import random
from rasa_sdk import Action, Tracker
from rasa_sdk.executor import CollectingDispatcher

# open json file 
cocktails = open('cocktail.json')

# returns json object as dictionary
cocktails_dict = json.load(cocktails)

```

```python
class action_store_cocktailname(Action):
   
    def name(self) -> Text:
        return "action_get_cocktail_recipe"
        
    def run(self, dispatcher: CollectingDispatcher,
            tracker: Tracker,
            domain: Dict[Text, Any]) -> List[Dict[Text, Any]]:
        
        cocktail = tracker.get_slot("cocktail")

        # Look up the cocktail recipe from the json file 
        recipe = lookup_cocktail_recipe(cocktail, cocktails_dict)

       # response
        dispatcher.utter_message(recipe)

        return []
```
Daraufhin wird das Rezept gefunden
```python
class action_store_cocktailname(Action):
   
    def name(self) -> Text:
        return "action_get_cocktail_recipe"
        
    def run(self, dispatcher: CollectingDispatcher,
            tracker: Tracker,
            domain: Dict[Text, Any]) -> List[Dict[Text, Any]]:
        
        cocktail = tracker.get_slot("cocktail")

        # Look up the cocktail recipe from the json file 
        recipe = lookup_cocktail_recipe(cocktail, cocktails_dict)

       # response
        dispatcher.utter_message(recipe)

        return []
```
2. Hatten wir mehrere Filter, die unsere JSONS durchfiltrierte
Unten ist nur ein Beispiel und zwar der die JSONS nach alkoholischen und nicht alkoholischen Cocktails filtert, gezeigt, den Una implementiert hat
```python
class action_store_alcohol(Action):
    def name(self) -> Text:
        return "action_store_alcohol"

    def run(self, dispatcher: CollectingDispatcher,
            tracker: Tracker,
            domain: Dict[Text, Any]) -> List[Dict[Text, Any]]:

        filter = tracker.get_slot("filter")
        cocktails = get_all_cocktails()

        # Filter the cocktails based on the user's preference
        if filter == "Alcoholic":
            filtered_cocktails = [c for c in cocktails if c["strAlcoholic"]]
        elif filter == "Non alcoholic":
            # is_alcoholic        
            filtered_cocktails = [c for c in cocktails if not c["strAlcoholic"]]
        else:
            filtered_cocktails = cocktails

        dispatcher.utter_message(filtered_cocktails)

        return []
```
3. Mussten wir eine Action erstellen, die einen Random Cocktail ausspuckt, dies hat Una mit dem randomizer erstellt.
```python
class action_random_recipe(Action):

    def name(self) -> str:
        return "action_random_recipe"

    def run(self, dispatcher: CollectingDispatcher,
            tracker: Tracker,
            domain: Dict[str, Any]) -> List[Dict[str, Any]]:
     
        entry = random.choice(list(cocktails_dict.items()))

        # TODO: entry[0] or just entry?? 
        response = f"Hier ein guter Cocktail für dich: {entry}!"
        dispatcher.utter_message(response)

        return []
```
