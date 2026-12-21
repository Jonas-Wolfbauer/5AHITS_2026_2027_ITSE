# Ü2 Wiederholung PHP

| Kategorie | Wert |
| ---- | ---- |
| Klasse | 5AHITS |
| Verfasser | Xu Matthias Chen, Jonas Franz Wolfbauer |
| Datum | 12.10.2026 |
| Fach | ITSE (Übungen) |
| Link | [Aufgabenstellung](https://www.franzmatejka.at/htl/doc/ITSI_5/itsi5-lab/02_php.html)

# KI Verwendung
Im Laufe dieses Berichts wurde KI vereinzelt verwendet.  
Verwendetete Tools:

- Google Suche (AI Overview)
- Claude Fehlersuche vom PHP Code
- Es wurde **kein** Code von generativer KI verwendet.

## Beispielhafter Anwedungsfall
Google Suche:
```
> input decimal values html 

Um Dezimalzahlen (Kommazahlen) in einem HTML-Eingabefeld zu erlauben, müssen Sie das step-Attribut des <input type="number">-Elements verwenden.
Standardmäßig akzeptiert das HTML5-Zahlenfeld nur ganze Zahlen (step="1").
...
```
Claude:
```
> Suche mir die Fehler in diesem PHP Programm und sag mir was ich verbessern sollte. (index.php hochgeladen)
...
``` 

# Übungen

## Übung  2.1 (PHP)

>**Aufgabenstellung**
>Wiederhole PHP Grundlagen, z.B. w3schools  
>Arbeitsbericht: Cheat Sheet der wichtigsten PHP Befehle und Konstrukte.

PHP ist in der Lage Quelltext zur Laufzeit zu generieren.


**PHP Blöcke und Kommentare**  
PHP Kann nur in PHP Blöcken ausgeführt werden, welche willkürlich zwischen HTML Code platziert werden können.
```PHP
<?php
// This is a single line comment.
/*
  This
  is
  a
  multiline
  comment.
*/
?>
```

| Befehl / Keyword / Funktionen   | Beschreibung |
| ------------------  | ------------ |
| ``echo``            | Gibt Output in Dokument aus (z.B. kann HTML Code so generiert werden). Kann mehrere Argumente übernehmen. |
| ``print``           | Gibt Output in Dokument aus - ähnlich zu ``echo``, nimmt jedoch nur einen Parameter und returned 1. ||
| ``$variableName``       | Variablen werden immer mit ``$`` deklariert. Variablentypen müssen **nicht** spezifiziert werden. |
| ``if`` / ``else`` / ``elseif`` | Werden bei bool'schen Bedingungen aufgerufen. |
| Schleife | Es gibt ``for``, ``while`` oder auch ``foreach`` Schleifen. |
| ``var_dump()`` | Nimmt beliebige Objekte als Übergabeparameter und liefert dessen Typ zurück. |
| ``function()`` | Funktionen werden mit dem ``function`` Keyword deklariert. |
| ``(<Datatype>)`` | Typecasts sind möglich und werden vor dem Wert bzw. der Variable geschrieben. |
| Stringfunktionen | ``strlen()`` (Stringlänge), ``str_word_count()`` (Anzahl der Wörter in einem String) , ... |
| Mathematische Funktionen | ``pi()`` (liefert Pi), ``min()``/``max()`` (liefert größten/kleinsten Wert), ... |

**Quellen**
- [w3schools PHP](https://www.w3schools.com/php/)

## Übung 2.2 (PHP Aufgaben)

>**Aufgabenstellung**
>Implementiere folgenden Aufgaben:

### Notenverwaltung

>**Aufgabenstellung**
>- Mehrere Noten über ein Formular eingeben
>- Noten in einem Array speichern
>- Durchschnitt, beste/schlechteste Note und Anzahl der positiven Noten berechnen
>- Ausgabe als HTML-Tabelle

```PHP
<?php
    session_start();

    if (!isset($_COOKIE["PHPSESSID"]))
    {
        echo "<div>No grades have been entered yet.</div>";
        $_SESSION["subjects"] = [];
        $_SESSION["grades"] = [];
        $_SESSION["containsGrades"] = false;
    }
    else
    {
        // trim removes spaces
        if (isset($_POST["subject"]) && isset($_POST["grade"]) && trim($_POST["subject"]) != "")
        {
            array_push($_SESSION["subjects"], $_POST["subject"]);
            array_push($_SESSION["grades"], $_POST["grade"]);

            $_SESSION["containsGrades"] = true;
        }

        if ($_SESSION["containsGrades"] == true)
        {
            $size = count($_SESSION["grades"]);
            $positiveGrades = 0;

            echo "<h1>Grades</h1>";
            echo "<table>";
            echo "<tr>";
            echo "<th>Subject</th>";
            echo "<th>Grade</th>";
            echo "</tr>";

            for ($i = 0; $i < $size; $i++)
            {
                echo "<tr>";
                echo "<td>" . $_SESSION["subjects"][$i] . "</td>";
                echo "<td>". $_SESSION["grades"][$i] ."</td>";
                echo "</tr>";

                // re-use this foor loop for positive grade evaluation
                if ($_SESSION["grades"][$i] <= 4)
                {
                    $positiveGrades++;
                }
               
            }
            echo "</table>";
        }
        else
        {
            echo "<div>No grades have been entered yet.</div>";
        }

        echo "<h1>Statistics</h1>";
        echo "<table>";
            echo "<tr>";
                echo "<th>Criteria</th>";
                echo "<th>Grade</th>";
            echo "</tr>";
            echo "<tr>";
                echo "<td>Count</td>";
                echo "<td>" . $size . "</td>";
            echo "</tr>";
            echo "<tr>";
                echo "<td>Worst</td>";
                echo "<td>" . max($_SESSION["grades"]) . "</td>";
            echo "</tr>";
            echo "<tr>";
                echo "<td>Best</td>";
                echo "<td>" . min($_SESSION["grades"]) . "</td>";
            echo "</tr>";
            echo "<tr>";
                echo "<td>Average</td>";
                echo "<td>" . round((array_sum($_SESSION["grades"]) / count($_SESSION["grades"])), 2) . "</td>";
            echo "</tr>";
            echo "<tr>";
                echo "<td>Passed</td>";
                echo "<td>" . $positiveGrades . " (out of " . $size . ")</td>";
        echo "</table>";
    }
?>

<h1>Notenverwaltung</h1>
<form method="post">
    <input type="text" name="subject" min="1" max="5">
    <select name="grade">
        <option value="1">1 (Sehr gut)</option>
        <option value="2">2 (Gut)</option>
        <option value="3">3 (Befriedigend)</option>
        <option value="4">4 (Genügend)</option>
        <option value="5">5 (Nicht genügend)</option>
    </select>
    <br><br>
    <input type="submit">
</form>

<style>
    html {
        font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    }

    table {
        text-align: center;
        border-collapse: collapse;
        border: 1px solid black;
        width: 12%;
    }

    th {
        border-bottom: 1px solid black;
        background-color: lightgray;
    }
</style>
```

**Quellen**
- [Pixelpilot PHP Formulare](https://pixelpilot.github.io/webdev/php_mysql/20_formulare.html)
- [HTML Tables](https://www.w3schools.com/html/html_tables.asp)
- [CSS](https://www.w3schools.com/cssref/pr_border-collapse.php)

### Passwort-Generator

>**Aufgabenstellung**
>- Länge über ein Formular festlegen
>- Zufälliges Passwort erzeugen
>- Optionen: Groß-/Kleinbuchstaben, Zahlen, Sonderzeichen

#### Version 1
```PHP
<h1>Passwortgenerator</h1>

<?php

// Source - https://stackoverflow.com/q/6101956
// Posted by nunos, modified by community. See post 'Timeline' for change history
// Retrieved 2026-10-12, License - CC BY-SA 3.0

function randomPassword($laenge) 
{
    $alphabet = "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789!@#$%^&*()_-=+;:,.?";
    for ($i = 0; $i < $laenge; $i++) 
    {
        $n = rand(0, strlen($alphabet)-1);
        $pass[$i] = $alphabet[$n];
    }
    // implode() joins array elements with a string -> macht aus einem Array einen String
    return implode("", $pass); 
}

$anzahl = 0;
$passwort = "";
if (isset($_GET["laenge"]))
{
    $anzahl = $_GET["laenge"];
    $passwort = randomPassword($anzahl);
}
?>



<form action="<?php echo $_SERVER["PHP_SELF"]?>" method="get">
    <input type="number" name="laenge" placeholder="Länge" value ="<?php echo $laenge?>">
    <input type="submit"value="Sei freundlich zu mir!">
</form>

<?php

echo "<h2>Dein Passwort: </h2>";
if (isset($_GET["laenge"]))
{
    echo "$passwort";
}
?>
```
#### Version 2
```PHP
<h1>Passwortgenerator</h1>

<?php

// Source - https://stackoverflow.com/q/6101956
// Posted by nunos, modified by community. See post 'Timeline' for change history
// Retrieved 2026-10-12, License - CC BY-SA 3.0

function randomPassword($laenge) 
{
    $alphabet = "abcdefghijklmnopqrstuvwxyz";

    // schaut ob die Checkbox angehackt ist unf fügt die Option hinzu
    if (isset($_GET["Großbuchstaben"]) && $_GET["Großbuchstaben"] == 1)
    {
        // += geht nur bei zahlen
        $alphabet .= "ABCDEFGHIJKLMNOPQRSTUVWXYZ";
    }
    if (isset($_GET["zahl"]) && $_GET["zahl"] == 1)
    {
        $alphabet .= "0123456789";
    }
    if (isset($_GET["sonderzeichen"]) && $_GET["sonderzeichen"] == 1)
    {
        $alphabet .= "!@#$%^&*()_-=+;:,.?";
    }
    
    for ($i = 0; $i < $laenge; $i++) 
    {
        $n = rand(0, strlen($alphabet)-1);
        $pass[$i] = $alphabet[$n];
    }
    // implode() joins array elements with a string -> macht aus einem Array einen String
    return implode("", $pass); 
}

$anzahl = 0;
$passwort = "";
if (isset($_GET["laenge"]))
{
    $anzahl = $_GET["laenge"];
    $passwort = randomPassword($anzahl);
}
?>



<form action="<?php echo $_SERVER["PHP_SELF"]?>" method="get">
    <input type="number" name="laenge" placeholder="Länge" value ="<?php echo $laenge?>"> <br>
    <input type="checkbox" name="Großbuchstaben" value="1"> Großbuchstaben <input type="checkbox" name="zahl" value="1"> Zahlen <input type="checkbox" name="sonderzeichen" value="1"> Sonderzeichen<br>
    <input type="submit"value="Sei freundlich zu mir!">
</form>

<?php

echo "<h2>Dein Passwort: </h2>";
if (isset($_GET["laenge"]))
{
    echo "$passwort";
}

?>
```
<img width="985" height="391" alt="image" src="https://github.com/user-attachments/assets/881a924d-5986-4301-8a00-a47bbb7292e6" />


**Quellen**
- [Generating a random password in php](https://stackoverflow.com/questions/6101956/generating-a-random-password-in-php)

### Zahlenratespiel

>**Aufgabenstellung**
>- Server erzeugt eine Zufallszahl
>- Benutzer gibt einen Tipp ab
>- PHP antwortet mit „zu hoch“, „zu niedrig“ oder „richtig“
> -Anzahl der Versuche mitzählen

Keine Zeit mehr für Erarbeitung der Aufgabe.
