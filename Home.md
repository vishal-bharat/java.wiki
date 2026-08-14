<html><head></head><body><h1>Java Strings</h1>
<p>In Java, <code>String</code> is an object that represents a sequence of character values. Note: it is <strong>not</strong> an array of <code>char</code> values, because arrays are mutable and <code>String</code> is not.</p>
<p><code>String</code> implements three interfaces:</p>
<ol>
<li><code>CharSequence</code></li>
<li><code>Serializable</code></li>
<li><code>Comparable</code></li>
</ol>
<p>Java provides three classes for working with strings:</p>
<ol>
<li><code>java.lang.String</code></li>
<li><code>java.lang.StringBuffer</code></li>
<li><code>java.lang.StringBuilder</code></li>
</ol>
<p>All three are <strong>final</strong> classes.</p>
<ul>
<li>There is no <code>reverse()</code> or <code>delete()</code> method on <code>String</code>, but <code>StringBuffer</code> and <code>StringBuilder</code> have them.</li>
<li>A <code>String</code> object can be created without the <code>new</code> operator (via a literal); <code>StringBuffer</code> and <code>StringBuilder</code> cannot.</li>
</ul>
<hr>
<h2>How Strings Are Stored in Memory</h2>
<p>Strings can be created two ways — using a literal, or using <code>new</code>:</p>
<pre><code class="language-java">String str1 = "Java";
String str2 = new String("J2ee");
</code></pre>
<p>Program memory is divided into <strong>stack</strong> (execution) and <strong>heap</strong> (storage). A portion of the heap is reserved for strings created via literals — this is called the <strong>String Constant Pool (SCP)</strong>.</p>
<ul>
<li>Literal → stored in the String Constant Pool.</li>
<li><code>new</code> → stored in heap memory (outside the pool).</li>
</ul>
<blockquote>
<p><strong>Note:</strong> There can never be two objects with the same content in the String Constant Pool.</p>
</blockquote>
<blockquote>
<p><strong>Since Java 7:</strong> the String Constant Pool lives in the <strong>heap</strong>, not PermGen/Metaspace as in older JVMs. Many diagrams (including older tutorials) still show it as a separate memory region — that's outdated post-Java 7.</p>
</blockquote>
<pre><code class="language-java">public final class String implements
    java.io.Serializable, Comparable&lt;String&gt;, CharSequence {
    private final char value[];
}
</code></pre>
<h3>Literal vs <code>new</code></h3>
<p>When you create a string via a <strong>literal</strong>, the JVM checks the pool first. If a matching object already exists, it returns that reference — no new object is created. Only if the content differs does it create a new object.</p>
<p>When you create a string via <strong><code>new</code></strong>, a new object is created every time, regardless of whether matching content exists elsewhere.</p>
<pre><code class="language-java">public static void main(String[] args) {
    String s1 = new String("java");
    String s2 = new String("java");
    System.out.println(s1 == s2); // false

    String s3 = "java";
    String s4 = "java";
    System.out.println(s3 == s4); // true
}
</code></pre>
<ul>
<li><code>s1</code> and <code>s2</code> → two separate objects in heap memory.</li>
<li><code>s3</code> and <code>s4</code> → both point to the same object in the String Constant Pool.</li>
</ul>
<blockquote>
<p><code>==</code> compares physical memory address (reference), not content.</p>
</blockquote>
<p><strong>Summary:</strong> No two <code>String</code> objects with the same content can coexist in the String Constant Pool. But two objects with the same content <em>can</em> coexist in heap memory (outside the pool).</p>
<hr>
<h2>String Comparison</h2>
<p>Three tools for comparison:</p>

Tool | What it compares
-- | --
== | Physical memory address (reference)
.equals() | Content (overridden from Object in String)
.hashCode() | Integer hash of content (overridden from Object in String)


<pre><code class="language-java">String s1 = "Java";
String s2 = "Java";
String s3 = new String("Java");

assertEquals(s1, s3); // passes — same content
assertSame(s1, s2);   // passes — same pool object
assertNotSame(s1, s3); // passes — s3 is a distinct heap object
</code></pre>
<blockquote>
<p>In real test suites, <strong>always use <code>assertEquals()</code> for String content checks</strong> — <code>assertSame()</code> is reserved for the rare case where object identity itself matters (e.g. testing a cache or pool implementation), not for normal business-logic assertions. Using <code>assertSame()</code> on strings by mistake is a classic flaky-test bug, since it's sensitive to interning behavior that's easy to get wrong.</p>
</blockquote>
<hr>
<h2>Miscellaneous Notes</h2>
<ol>
<li>Unlike C/C++, Java strings are <strong>not</strong> null-terminated — they're objects, not char arrays.</li>
<li><code>String</code> is not a keyword — it's a class name.</li>
<li>Java provides <code>compareTo()</code> / <code>compareToIgnoreCase()</code> in addition to <code>equals()</code> / <code>equalsIgnoreCase()</code>.</li>
</ol>
<hr>
<h2>Interview Questions</h2>
<p><strong>1. What's the similarity between <code>String</code> and <code>StringBuffer</code>?</strong>
Both are thread-safe.</p>
<p><strong>2. How do you remove all whitespace from a String?</strong></p>
<pre><code class="language-java">String inputString = "Wipro Technologies Chennai";
String replaced = inputString.replaceAll("\\s", "");
</code></pre>
<p><strong>3. Can you call <code>String</code> methods directly on string literals?</strong>
Yes:</p>
<pre><code class="language-java">"abc".charAt(0);
"abc".compareTo("abc");
"abc".indexOf('c');
</code></pre>
<p><strong>4. Why are strings immutable in Java?</strong></p>
<ul>
<li><strong>Security</strong> — immutable strings can safely hold sensitive data (usernames, passwords) without risk of unexpected modification.</li>
<li><strong>Thread safety</strong> — usable across threads without synchronization.</li>
<li><strong>Class loading integrity</strong> — class names are represented as strings; if they were mutable, the wrong class could potentially be loaded.</li>
</ul>
<p><strong>5. (Bonus, post-Java 7 gotcha) Where does the String Constant Pool live?</strong>
In the <strong>heap</strong>, since Java 7. Before that, it lived in PermGen. Interviewers sometimes use this to check whether your understanding is current.</p>
<p><strong>6. Why is <code>str.matches(regex)</code> a bad idea inside a loop that runs thousands of times?</strong>
It compiles the regex <code>Pattern</code> fresh on every call. For repeated validation, compile the <code>Pattern</code> once outside the loop and reuse a <code>Matcher</code>.</p>
<p><strong>7. Is <code>"a" + "b" + "c"</code> in a single line as bad as loop concatenation?</strong>
No — the compiler optimizes simple, single-expression concatenation into a <code>StringBuilder</code> automatically. The real cost is <strong>loop-based</strong> concatenation (<code>result += x</code> across iterations), which the compiler can't optimize away because each iteration is a separate statement.</p>
<p><strong>8. In a test, should you use <code>assertEquals()</code> or <code>assertSame()</code> to compare two Strings?</strong>
<code>assertEquals()</code> — it checks content via <code>.equals()</code>. <code>assertSame()</code> checks reference identity via <code>==</code>, which depends on interning behavior and is the wrong tool for ordinary business-logic assertions.</p>
<p><strong>9. What's the practical difference between <code>String.format()</code> and simple concatenation for building a log message?</strong>
<code>String.format()</code> is clearer for messages with multiple interpolated values and supports formatting specifiers (<code>%.2f</code>, <code>%05d</code>, etc.) — useful for things like formatting monetary amounts in banking contexts. For simple two-part concatenation, plain <code>+</code> is fine and arguably more readable.</p>
<p><strong>10. Does <code>switch</code> on a <code>String</code> use <code>==</code> or <code>.equals()</code> under the hood?</strong>
Neither directly at the bytecode level in the way you'd write it — the compiler uses the string's <code>hashCode()</code> to pick a branch, then confirms with <code>.equals()</code> to guard against hash collisions. This is a good example of <code>hashCode()</code>/<code>equals()</code> showing up in a language feature you might not expect.</p>
<p><strong>11. Why is <code>String</code> such a common choice as a <code>HashMap</code> key?</strong>
Because it's immutable (its hash code can never change after insertion, so it always stays findable in its bucket) and because <code>String</code> caches its computed hash code after the first call to <code>hashCode()</code>, making repeated lookups fast.</p>
<p><strong>12. What are "compact strings" in Java 9, and why were they introduced?</strong>
Since Java 9, <code>String</code> stores characters as a <code>byte[]</code> instead of a <code>char[]</code>: 1 byte per character if the content fits Latin-1, or 2 bytes (UTF-16) otherwise. It's a memory optimization — most real-world strings (English text, JSON keys, log lines) are pure ASCII, so this roughly halves their heap footprint with no behavior change.</p>
<p><strong>13. Is <code>String</code> a primitive type?</strong>
No. It's a class in <code>java.lang</code>, backed internally by a character/byte array — not a primitive like <code>int</code> or <code>boolean</code>. This trips up people coming from a C/C++ background, where strings are just char arrays with no object identity.</p>
<p><strong>14. What does <code>String.intern()</code> return if the string is already in the pool?</strong>
A reference to the existing pooled object — not a new one. That's the entire point of interning: guaranteeing at most one object per unique content in the pool.</p>
<p><strong>15. Quick coding check — how would you check if two strings are anagrams of each other?</strong>
Sort both strings' characters and compare, or build a character-frequency map for each and compare maps — the same frequency-counting pattern shown above under "Counting Character Occurrences" extends directly to this.</p>
<hr>
<h2>Deutsch — Häufig gestellte Fragen (German Translation)</h2>
<blockquote>
<p>A dedicated, German-sourced set of String-specific interview questions wasn't found online — German-language interview-prep pages mostly cover Java interviews in general, not String-specific deep dives. The questions below are translations of the English set above, useful if you're interviewing in German or want to practice explaining these concepts auf Deutsch.</p>
</blockquote>
<p><strong>1. Was ist die Ähnlichkeit zwischen <code>String</code> und <code>StringBuffer</code>?</strong>
Beide sind threadsicher (thread-safe).</p>
<p><strong>2. Wie entfernt man alle Leerzeichen aus einem String?</strong>
Mit der Methode <code>replaceAll()</code>:</p>
<pre><code class="language-java">String eingabe = "Wipro Technologies Chennai";
String ersetzt = eingabe.replaceAll("\\s", "");
</code></pre>
<p><strong>3. Kann man <code>String</code>-Methoden direkt auf einem String-Literal aufrufen?</strong>
Ja:</p>
<pre><code class="language-java">"abc".charAt(0);
"abc".compareTo("abc");
"abc".indexOf('c');
</code></pre>
<p><strong>4. Warum sind Strings in Java unveränderlich (immutable)?</strong></p>
<ul>
<li><strong>Sicherheit</strong> — unveränderliche Strings können sicher sensible Daten speichern (Benutzernamen, Passwörter), da sie nicht unerwartet verändert werden können. Strings werden zudem beim Class Loading und bei Netzwerkverbindungen verwendet — wären sie veränderlich, könnten Angreifer Pfade oder URLs nachträglich manipulieren.</li>
<li><strong>Thread-Sicherheit</strong> — nutzbar über mehrere Threads hinweg ohne Synchronisierung.</li>
<li><strong>Integrität beim Class Loading</strong> — Klassennamen werden als Strings dargestellt; wären sie veränderlich, könnte theoretisch die falsche Klasse geladen werden.</li>
</ul>
<p><strong>5. (Bonus, Java-7-Falle) Wo befindet sich der String Constant Pool?</strong>
Seit Java 7 im <strong>Heap</strong>. Davor lag er im PermGen. Interviewer nutzen diese Frage manchmal, um zu prüfen, ob der Wissensstand aktuell ist.</p>
<p><strong>6. Warum ist <code>str.matches(regex)</code> in einer Schleife mit tausenden Durchläufen problematisch?</strong>
Bei jedem Aufruf wird das Regex-Pattern neu kompiliert. Für wiederholte Validierungen sollte man das <code>Pattern</code> einmal außerhalb der Schleife kompilieren und einen <code>Matcher</code> wiederverwenden.</p>
<p><strong>7. Ist <code>"a" + "b" + "c"</code> in einer Zeile genauso schlecht wie Verkettung in einer Schleife?</strong>
Nein — der Compiler optimiert einfache Verkettungen in einer einzelnen Anweisung automatisch zu einem <code>StringBuilder</code>. Das eigentliche Problem ist Verkettung <strong>innerhalb einer Schleife</strong> (<code>result += x</code> über mehrere Durchläufe), da der Compiler das nicht wegoptimieren kann.</p>
<p><strong>8. Sollte man in einem Test <code>assertEquals()</code> oder <code>assertSame()</code> verwenden, um zwei Strings zu vergleichen?</strong>
<code>assertEquals()</code> — es prüft den Inhalt über <code>.equals()</code>. <code>assertSame()</code> prüft Referenzidentität über <code>==</code>, was vom Interning-Verhalten abhängt und für gewöhnliche Business-Logik-Assertions das falsche Werkzeug ist.</p>
<p><strong>9. Was ist der praktische Unterschied zwischen <code>String.format()</code> und einfacher Verkettung für eine Log-Nachricht?</strong>
<code>String.format()</code> ist übersichtlicher bei mehreren eingefügten Werten und unterstützt Formatierungsangaben (<code>%.2f</code>, <code>%05d</code> usw.) — nützlich z. B. für Geldbeträge im Banking-Kontext. Bei einfacher Zwei-Teil-Verkettung ist <code>+</code> ausreichend und oft lesbarer.</p>
<p><strong>10. Verwendet <code>switch</code> bei einem <code>String</code> intern <code>==</code> oder <code>.equals()</code>?</strong>
Keines von beidem direkt auf Bytecode-Ebene — der Compiler nutzt den <code>hashCode()</code> des Strings, um einen Zweig auszuwählen, und bestätigt anschließend mit <code>.equals()</code>, um Hash-Kollisionen auszuschließen.</p>
<p><strong>11. Warum ist <code>String</code> ein so beliebter Schlüsseltyp für <code>HashMap</code>?</strong>
Weil er unveränderlich ist (der Hashcode kann sich nach dem Einfügen nie ändern) und weil <code>String</code> seinen berechneten Hashcode nach dem ersten Aufruf von <code>hashCode()</code> zwischenspeichert — das macht wiederholte Lookups schnell.</p>
<p><strong>12. Was sind „Compact Strings" seit Java 9, und warum wurden sie eingeführt?</strong>
Seit Java 9 speichert <code>String</code> Zeichen als <code>byte[]</code> statt als <code>char[]</code>: 1 Byte pro Zeichen, wenn der Inhalt in Latin-1 passt, sonst 2 Byte (UTF-16). Es handelt sich um eine Speicheroptimierung — die meisten realen Strings (englischer Text, JSON-Schlüssel, Log-Zeilen) sind reines ASCII, wodurch sich der Heap-Verbrauch etwa halbiert, ohne das Verhalten zu ändern.</p>
<p><strong>13. Ist <code>String</code> ein primitiver Datentyp?</strong>
Nein. Es ist eine Klasse im Paket <code>java.lang</code>, intern durch ein Zeichen-/Byte-Array realisiert — kein primitiver Typ wie <code>int</code> oder <code>boolean</code>.</p>
<p><strong>14. Was gibt <code>String.intern()</code> zurück, wenn der String bereits im Pool vorhanden ist?</strong>
Eine Referenz auf das bereits vorhandene Objekt im Pool — kein neues Objekt. Genau das ist der Zweck des Internierens: höchstens ein Objekt pro eindeutigem Inhalt im Pool.</p>
<p><strong>15. Kurzer Coding-Check — wie prüft man, ob zwei Strings Anagramme sind?</strong>
Entweder beide Strings zeichenweise sortieren und vergleichen, oder für beide eine Zeichenhäufigkeits-Map erstellen und vergleichen — das gleiche Muster wie oben unter „Counting Character Occurrences".</p></body></html>