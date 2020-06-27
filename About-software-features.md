# CalAc

**CalAc** will show you useful information for string instruments' chord analysis, especially to know about its feasibility.
The software assigns the tones to the strings in order. So the first note that you press, is assigned to the 4th string;
the second one is assigned to the 3th string; and so on.

### The fingerboard representation

The figerboard is represented with a grey rectangle with black lines (see the image below). It is graduated on the left
by halftones. Circular indicators show the tone placement at the string. The limited size of the fingerboard can show up
to an octave plus a perfect fifth. If you click a tone beyond the range for the string that the software is considering,
it will ignore the tone until you click one that fits in it. If you click a tone underneath the open string's frequency,
the indicator will be placed out of the fingerboard. Finally, the open strings will be represented by the indicator just
over the string's name.

![Fingerboard representation](https://github.com/rvalla/CalAc/blob/master/assets/img/tastiera.png)

### The indicators' color code
The circular indicators may be green, black, yellow or red. Green is used for open strings, because the player not need
to stop that tone. Black is used for the tones in normal playing situation. Yellow ones are used to represent situations
that can carry tuning difficulties. Red is reserved for imposible or very difficult fingers distribution.

### Distance data
After discarding tones out of range and open strings, **CalAc** will calculate the total distance to be covered by the
player's fingers (index to little fingers) in halftones, and will show it with a slider. This information is very useful
for chord's feasibility evaluation.

For more information about orchestral string's chords you can see the spanish article
["Acerca de los acordes en los instrumentos de cuerda"](https://www.academia.edu/1897713/Acerca_de_los_acordes_en_los_instrumentos_de_cuerda_desde_su_visualizacion_en_la_tastiera_a_la_idea_de_Ertugrul_Sevsay_).
In english see the books by Norman del Mar ([Anatomy of the orchestra](http://www.amazon.com/Anatomy-Orchestra-Norman-Del-Mar/dp/0571250998/ref=la_B0034PPQXY_1_1?s=books&ie=UTF8&qid=1398543074&sr=1-1))
and Ertugrul Sevsay ([The Cambridge guide to orchestration](http://www.amazon.com/Cambridge-Guide-Orchestration-Ertu-Sevsay/dp/1107025168/ref=sr_1_1?s=books&ie=UTF8&qid=1398543103&sr=1-1&keywords=ertugrul+sevsay)).

[Back to wiki home](https://github.com/rvalla/CalAc/wiki)