# Das Randles Ersatzschaltbild

## Meine Frage an Grok


- Ich habe ein Ersatzschaltbild. Die Vorgänge an der Elektrodenoberfläche werden durch die Parallelschaltung aus dem Transferwiderstand RT und der Doppelschichtkapazität Cdl beschrieben.  
Dann muss ich doch für die Parallelschaltung von RT und Cdl die Leitfähigkeiten addieren. Also:

- 1/RT + i · 2π · f · Cdl  
(wobei f die Wechselfrequenz ist)

- Von dieser Summe der Leitfähigkeiten muss ich dann den Kehrwert nehmen, um diesen Kehrwert – der wiederum ein komplexer Widerstand ist – zum Widerstand des Elektrolyten Rel addieren zu können.  Ich hätte dann gerne von dieser Gesamtimpedanz den Imaginärteil und den Realteil.






## Die Antwort von Grok

- Ja, genau – du beschreibst hier ein klassisches Randles-Äquivalenzschaltbild ohne Diffusionsanteil (Warburg-Element), also nur der Elektrolytwiderstand $R_{el}$ in Serie mit der Parallelschaltung aus Ladungstransferwiderstand $R_T$ (oft auch $R_{ct}$ genannt) und Doppelschichtkapazität $C_{dl}$.
- Mein Einschub: Findet man hier $\rightarrow$ [Discuss. Faraday Soc., 1947,1, 11-19](https://pubs.rsc.org/en/content/articlelanding/1947/df/df9470100011)

Oder offline [hier](df9470100011.pdf)

Deine Vorgehensweise ist absolut korrekt: Man berechnet zuerst die Admittanz (Leitfähigkeit) der Parallelschaltung, nimmt den Kehrwert davon (um den komplexen Widerstand der Parallel-Schaltung zu bekommen) und addiert dann $R_{el}$.

Lass uns das Schritt für Schritt ableiten, damit es transparent ist. Ich verwende dabei die übliche Notation mit $\omega = 2\pi f$ (Winkelfrequenz), da das in der Literatur Standard ist – es vereinfacht die Formeln etwas, aber du kannst $\omega$ jederzeit durch $2\pi f$ ersetzen.

### Schritt 1: Admittanz der Parallelschaltung
Die Admittanz $Y$ (komplexe Leitfähigkeit) der Parallelschaltung aus $R_T$ und $C_{dl}$ ist die Summe der einzelnen Admittanzen:

- Admittanz von $R_T$: $Y_{R_T} = \frac{1}{R_T}$
- Admittanz von $C_{dl}$: $Y_{C_{dl}} = j \omega C_{dl}$ (da die Impedanz eines Kondensators $Z_C = \frac{1}{j \omega C}$, also Admittanz $Y_C = j \omega C$)

Gesamt:  


$$ Y_{parallel} = \frac{1}{R_T} + j \omega C_{dl} $$

### Schritt 2: Impedanz der Parallelschaltung
Die Impedanz $Z_{parallel}$ ist der Kehrwert der Admittanz:

$$ Z_{parallel} = \frac{1}{Y_{parallel}} = \frac{1}{\frac{1}{R_T} + j \omega C_{dl}} $$

Um das zu vereinfachen, multiplizieren wir Zähler und Nenner mit $R_T$ (um den Bruch zu normieren):

$$ Z_{parallel} = \frac{R_T}{1 + j \omega R_T C_{dl}} $$

Jetzt trennen wir das in Real- und Imaginärteil. Dazu multiplizieren wir Zähler und Nenner mit der komplexen Konjugierten des Nenners (die ist $1 - j \omega R_T C_{dl}$):

$$ Z_{parallel} = \frac{R_T (1 - j \omega R_T C_{dl})}{(1 + j \omega R_T C_{dl})(1 - j \omega R_T C_{dl})} = \frac{R_T (1 - j \omega R_T C_{dl})}{1 + (\omega R_T C_{dl})^2} $$

Der Nenner ist rein reell: $1^2 + (\omega R_T C_{dl})^2 = 1 + (\omega R_T C_{dl})^2$.

Also:

- Realteil von $Z_{parallel}$: $\dfrac{R_T}{1 + (\omega R_T C_{dl})^2}$
- Imaginärteil von $Z_{parallel}$: $-\dfrac{\omega R_T^2 C_{dl}}{1 + (\omega R_T C_{dl})^2}$ (das Minuszeichen kommt vom $-j$-Term)

### Schritt 3: Gesamtimpedanz
Die Gesamtimpedanz $Z$ ist einfach $R_{el}$ plus $Z_{parallel}$ (da sie in Serie sind):

$$ Z = R_{el} + Z_{parallel} = R_{el} + \frac{R_T}{1 + j \omega R_T C_{dl}} $$

Dementsprechend:

- **Realteil $Z'$**:
- 
-  $R_{el} + \dfrac{R_T}{1 + (\omega R_T C_{dl})^2}$
- **Imaginärteil $Z''$**:
- 
-  $-\dfrac{\omega R_T^2 C_{dl}}{1 + (\omega R_T C_{dl})^2}$ (kein Beitrag von $R_{el}$, da der rein reell ist)

### Zusätzliche Hinweise zur Interpretation
- Im Nyquist-Plot ergibt das einen Halbkreis: Der Durchmesser des Halbkreises ist $R_T$ (von $R_{el}$ bis $R_{el} + R_T$ auf der Realachse), und die maximale Höhe (bei $\omega = \frac{1}{R_T C_{dl}}$) ist $-\frac{R_T}{2}$ auf der Imaginärachse.
- Wenn du numerische Werte für $R_{el}$, $R_T$, $C_{dl}$ und $f$ hast, kann man das leicht plotten oder berechnen – sag Bescheid, falls du ein Beispiel brauchst (z. B. mit Python/Sympy für symbolische oder numerische Auswertung).
- Falls es Diffusion gibt, käme noch ein Warburg-Element in Serie zur $R_T$, was den Plot bei niedrigen Frequenzen zu einer 45°-Geraden macht.

Falls du das mit spezifischen Werten ausrechnen oder erweitern möchtest (z. B. mit CPE statt C, oder mit Warburg), lass es mich wissen!


## Frage nach dem Phasenwinkel 

### Phasenwinkel φ als Funktion der Frequenz

Der exakte Phasenwinkel der Gesamtimpedanz ist:

$$
\varphi(\omega) = \arctan\left( \frac{ \mathrm{Im}(Z) }{ \mathrm{Re}(Z) } \right)
$$

mit

$$
\mathrm{Re}(Z) = R_{el} + \frac{R_T}{1 + (\omega R_T C_{dl})^2}
$$

$$
\mathrm{Im}(Z) = -\frac{\omega R_T^2 C_{dl}}{1 + (\omega R_T C_{dl})^2}
$$

Also vollständig:

$$
\varphi(\omega) = \arctan\left( \frac{ -\dfrac{\omega R_T^2 C_{dl}}{1 + (\omega R_T C_{dl})^2} }{ R_{el} + \dfrac{R_T}{1 + (\omega R_T C_{dl})^2} } \right)
$$

In der Praxis (und in den meisten Nyquist- und Bode-Plots) wird der Phasenwinkel **negativ** angegeben:

$$
\varphi(\omega) = -\arctan\left( \frac{ \dfrac{\omega R_T^2 C_{dl}}{1 + (\omega R_T C_{dl})^2} }{ R_{el} + \dfrac{R_T}{1 + (\omega R_T C_{dl})^2} } \right)
$$

**Gute Näherung** (wenn $R_{el}$ deutlich kleiner als $R_T$ ist):

$$
\varphi(\omega) \approx -\arctan(\omega R_T C_{dl})
$$

Der Wertebereich liegt üblicherweise zwischen **0°** und **–90°**.

### Charakteristische Punkte

- Bei sehr hohen Frequenzen ($\omega \to \infty$): $\varphi \to 0^\circ$
- Bei sehr niedrigen Frequenzen ($\omega \to 0$): $\varphi \to 0^\circ$
- Maximum der Phasenverschiebung (stärkste negative Phase) in der Nähe von:

$$
\omega_{\text{max}} \approx \frac{1}{R_T C_{dl}}
$$

Der genaue Maximalwert hängt von $R_{el}/R_T$ ab und liegt typischerweise zwischen **–45°** und **–80°**.
