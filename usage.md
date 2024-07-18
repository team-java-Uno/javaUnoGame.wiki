# SEPE Uno Game - Usage

## German:

Die Nutzung des **SEPE Uno Game** erfordert ein grundlegendes Verständnis der Klassen und ihrer Funktionen, die eng miteinander verknüpft sind, um das Spiel zu steuern und zu verwalten.

---

### `UnoCards`

- **Wichtigkeit**: Die Klasse `UnoCards` repräsentiert die Uno-Karten im Spiel. Jede Karte hat eine Farbe, einen Wert und eine Punktzahl. Diese Eigenschaften sind entscheidend für das Spielgeschehen, da sie bestimmen, welche Karten ein Spieler spielen kann und wie Punkte berechnet werden.
  
---

### `CardDeck`

- **Wichtigkeit**: Das `CardDeck` ist die zentrale Struktur, die alle Uno-Karten enthält. Das Deck wird initialisiert, gemischt und verwendet, um Karten an Spieler zu verteilen. Ein korrekt funktionierendes Deck ist essentiell für das reibungslose Spielen des Uno-Spiels.

---

### `Player`

- **Wichtigkeit**: Die Klasse `Player` repräsentiert die Spieler im Spiel. Jeder Spieler hat eine Hand mit Uno-Karten, die er spielen kann. Spieler können Karten ziehen, Karten spielen und ihre Hand verwalten. Diese Klasse ist kritisch für die Interaktionen zwischen den Spielern und dem Spiel selbst.

---

### `Game`

- **Wichtigkeit**: Die Klasse `Game` orchestriert das gesamte Spielgeschehen. Sie verwaltet die Spielerliste, das Kartendeck, den Spielverlauf und alle Spielregeln. Ohne diese Klasse wäre das Spiel nicht in der Lage, seine verschiedenen Phasen wie das Ziehen von Karten, das Spielen von Karten und das Überprüfen der Spielregeln zu koordinieren.

---

### Erweiterungsmöglichkeiten:

- **Neue Spielregeln hinzufügen**: Der nächste Entwickler könnte neue Spielregeln implementieren, indem er die Methoden in der `Game`-Klasse erweitert oder überschreibt, die für die Spielregeln verantwortlich sind. Zum Beispiel könnte eine neue Regel hinzugefügt werden, die besagt, dass Spieler eine bestimmte Anzahl von Karten ziehen müssen, wenn sie eine bestimmte Karte spielen.

- **AI-Verbesserungen**: Die `AI`-Klasse kann erweitert werden, um die KI der computergesteuerten Spieler intelligenter zu machen. Dies könnte durch Hinzufügen neuer Strategien geschehen, die basierend auf dem aktuellen Spielzustand entscheiden, welche Karte gespielt werden soll.

---

## English:

Using **SEPE Uno Game** requires a fundamental understanding of the classes and their functions, which are closely interconnected to control and manage the game.

---

### `UnoCards`

- **Importance**: The `UnoCards` class represents the Uno cards in the game. Each card has a color, a value, and a point value. These properties are crucial for gameplay as they determine which cards a player can play and how points are calculated.

---

### `CardDeck`

- **Importance**: The `CardDeck` is the central structure that holds all Uno cards. The deck is initialized, shuffled, and used to deal cards to players. A properly functioning deck is essential for smooth gameplay of the Uno game.

---

### `Player`

- **Importance**: The `Player` class represents the players in the game. Each player has a hand of Uno cards that they can play. Players can draw cards, play cards, and manage their hand. This class is critical for the interactions between players and the game itself.

---

### `Game`

- **Importance**: The `Game` class orchestrates the entire gameplay. It manages the player list, the card deck, the game flow, and all game rules. Without this class, the game would not be able to coordinate its various phases such as drawing cards, playing cards, and checking game rules.

---

### Expansion Opportunities:

- **Adding New Game Rules**: The next developer could implement new game rules by extending or overriding methods in the `Game` class responsible for game rules. For example, a new rule could be added stating that players must draw a certain number of cards when playing a specific card.

- **Improving AI**: The `AI` class can be expanded to make the AI of computer-controlled players smarter. This could be done by adding new strategies that decide which card to play based on the current game state.