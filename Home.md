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


<blockquote>
<p><code>equals()</code> / <code>hashCode()</code> are overridden in <code>String</code>, but <strong>not</strong> in <code>StringBuffer</code> / <code>StringBuilder</code> (they fall back to <code>Object</code>'s reference-based behavior). <code>toString()</code> is overridden in all three.</p>
</blockquote>
<h3>Performance benchmark (10,000 concatenations)</h3>
<pre><code>Time taken by String:        6ms
Time taken by StringBuffer:  2ms
Time taken by StringBuilder: 1ms
</code></pre>
<hr>
<h2>Counting Character Occurrences</h2>
<pre><code class="language-java">Map&lt;Character, Integer&gt; characterCountMap = new HashMap&lt;&gt;();
String inputString = "Bitter Butter";
char[] strArray = inputString.toCharArray();

for (char c : strArray) {
    if (characterCountMap.containsKey(c)) {
        characterCountMap.put(c, characterCountMap.get(c) + 1);
    } else {
        characterCountMap.put(c, 1);
    }
}

System.out.println(characterCountMap);
// {' '=1, B=2, r=2, t=4, e=2, u=1, i=1}

for (Map.Entry&lt;Character, Integer&gt; pair : characterCountMap.entrySet()) {
    if (pair.getValue() &gt; 1) {
        System.out.println(pair.getKey() + " is present " + pair.getValue() + " times");
    }
}
// B is present 2 times
// r is present 2 times
// t is present 4 times
// e is present 2 times
</code></pre>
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
In the <strong>heap</strong>, since Java 7. Before that, it lived in PermGen. Interviewers sometimes use this to check whether your understanding is current.</p></body></html>