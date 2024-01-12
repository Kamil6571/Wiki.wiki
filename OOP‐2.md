
## Målpinde

1. Eleven kan skelne mellem override og overload af metoder.
2. Eleven kan begrunde valget af "access modifiers"/virkefelter.
3. Eleven kan oprette og implementere et selvudviklet interface.
4. Eleven kan benytte funktion pointer/callback.
5. Eleven kan udarbejde UML klassediagrammer.
6. Eleven kan designe en simpel domænemodel baseret på best practice.
7. Eleven kan redegøre for betydningen af løs kobling og afhængigheder mellem moduler. 

```csharp
 static void GrajHistorie()
    {
        Zagadka[] zagadki = InicjalizujZagadki();

        foreach (var zagadka in zagadki)
        {
            WyswietlPodkreslonaHistorie(zagadka.Pytanie);
            GrajZagadke(zagadka);
        }

        Console.WriteLine("Gratulacje! Zakończyłeś wszystkie zagadki.");

        Console.ReadLine();
        WyswietlDekoracyjneMenuGlowne(); 
```

