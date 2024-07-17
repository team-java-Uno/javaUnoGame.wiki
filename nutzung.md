# Nutzung von `Game`

In diesem Abschnitt wird erklärt, wie das `Game`-Paket verwendet wird. Das Paket ermöglicht die Implementierung eines UNO-ähnlichen Kartenspiels.

## Übersicht

Das `Game`-Paket enthält die Hauptlogik für ein UNO-ähnliches Kartenspiel. Die Hauptkomponenten sind:

- `Game` Klasse: Verwaltet den Spielablauf.
- `CardDeck` Klasse: Repräsentiert das Kartendeck.
- `UnoCards` Klasse: Repräsentiert die UNO-Karten.
- `Player` Klasse: Repräsentiert die Spieler.
- `InputMenue` und `StartMenue` Klassen: Verwalten die Benutzereingaben und das Startmenü.

## Code-Struktur

Der Hauptcode befindet sich in der `Game` Klasse. Hier ist der vollständige Code der `Game` Klasse:

```java
package Games;

import Cards.*;
import Menues.InputMenue;
import Menues.StartMenue;

import java.util.ArrayList;
import java.util.List;

public class Game {
    public static void main(String[] args)
    {
        Game Game_1 = new Game();
        Game_1.Initializer();
        Game_1.GameLoop();
    }

    public static List<UnoCards> PlayedCards = new ArrayList<>();
    private List<Player> PlayerList;
    private CardDeck UnoCardDeck;
    private boolean reverseDirection;
    private int currentPlayerIndex;
    private CardColor currentCardColor;
    private CardValue currentCardValue;
    private InputMenue inputMenue;
    private StartMenue startMenue;

    private void Initializer()
    {
        PlayerList = new ArrayList<>();
        UnoCardDeck = new CardDeck(this);
        this.startMenue = new StartMenue(this, PlayerList);
        this.inputMenue = new InputMenue(this);

        PlayerList = startMenue.initPlayer();
        reverseDirection = false;
        currentPlayerIndex = 0;
    }

    private void GameLoop()
    {
        int roundIndex = 0;
        while(!CheckPlayerPoints())
        {
            roundIndex++;
            System.out.println("Starting Game.....");
            RoundLoop(roundIndex);
            PlayerList.get(0).points = 500;
        }
    }

    private void DealPlayerHand()
    {
        for (Player player : PlayerList)
        {
            for (int i = 0; i < 7; i++)
            {
                player.PlayerDrawCard(UnoCardDeck);
            }
        }
    }

    private boolean CheckPlayerPoints()
    {
        for (Player player : PlayerList)
        {
            if (player.points >= 500)
            {
                return true;
            }
        }
        return false;
    }

    private void RoundLoop(int roundIndex)
    {
        UnoCards firstCard;
        System.out.printf("Start Round %d \n", roundIndex);
        System.out.println("Dealing Card.....");

        DealPlayerHand();
        firstCard = InitStartingCard();
        System.out.printf("Starting Card %s_%s \n", firstCard.GetColor(), firstCard.GetValue());

        boolean isGameRunning = true;
        while(isGameRunning)
        {
            Player currentPlayer = PlayerList.get(currentPlayerIndex);
            System.out.printf("%s's turn. \n", currentPlayer);
            System.out.printf("Current card is: %s_%s ", currentCardColor, currentCardValue);
            currentPlayer.PrintPlayerHand();
            System.out.println("\n");

            if(currentPlayer.hasPlayableCard(this, currentCardColor, currentCardValue))
            {
                System.out.printf("Enter the index of the card you want to play: 0-%d", currentPlayer.GetPlayerHand().size() -1);
                int cardIndex = inputMenue.CheckUserInput(0, currentPlayer.GetPlayerHand().size()-1);
                UnoCards cards = currentPlayer.GetPlayerHand().get(cardIndex);

                if (isValidPlay(cards, currentCardColor, currentCardValue))
                {
                    currentPlayer.PlayCard(cards);
                    currentCardColor = cards.GetColor();
                    currentCardValue = cards.GetValue();
                    if (cards.GetColor() == CardColor.BLACK)
                    {
                        System.out.println("Choose a color: RED, YELLOW, GREEN, BLUE");
                        currentCardColor = CardColor.valueOf()
                    }
                }
            }

            isGameRunning = false;
        }
    }

    private UnoCards InitStartingCard()
    {
        UnoCards firstCard = UnoCardDeck.DrawCard();

        while(firstCard.GetColor() == CardColor.BLACK)
        {
            UnoCardDeck.AddCard(firstCard);
            UnoCardDeck.ShuffleCardDeck();
            firstCard = UnoCardDeck.DrawCard();
        }
        Game.PlayedCards.add(firstCard);
        currentCardColor = firstCard.GetColor();
        currentCardValue = firstCard.GetValue();
        return firstCard;
    }

    public boolean isValidPlay(UnoCards cards, CardColor Color, CardValue Value)
    {
        return true;
    }
}
