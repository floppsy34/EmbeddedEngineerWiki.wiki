<html>
<body>
<!--StartFragment--><html><head></head><body><p>In C, both <strong>unions</strong> and <strong>structs</strong> are used to group different types of data together under a single name. However, there are key differences between the two in terms of how the data is stored and accessed. Here's a comparison to highlight the differences:</p>
<h3>1. <strong>Memory Allocation</strong></h3>
<ul>
<li>
<p><strong>Structs</strong>: In a struct, each member gets its own memory location. The total memory size of a struct is the sum of the sizes of all its members (and possibly some padding for alignment).</p>
<p>Example of struct:</p>
<pre><code class="language-c">struct Person {
    int age;
    float height;
};
</code></pre>
<ul>
<li>The <code inline="">Person</code> struct will allocate memory for both <code inline="">age</code> (typically 4 bytes) and <code inline="">height</code> (typically 4 bytes), so the total size will be at least 8 bytes (depending on padding).</li>
</ul>
</li>
<li>
<p><strong>Unions</strong>: In a union, all members share the same memory location. The total size of a union is the size of the largest member. Only one member can be accessed at a time because they all share the same space in memory.</p>
<p>Example of union:</p>
<pre><code class="language-c">union Data {
    int i;
    float f;
    char c;
};
</code></pre>
<ul>
<li>The <code inline="">Data</code> union will allocate memory for the largest member, which is <code inline="">int</code>, <code inline="">float</code>, or <code inline="">char</code>. Typically, the size of the union will be the size of an <code inline="">int</code> or <code inline="">float</code> (whichever is larger, usually 4 bytes). All members will occupy the same 4 bytes, so you can only store one value at a time.</li>
</ul>
</li>
</ul>
<h3>2. <strong>Memory Usage</strong></h3>
<ul>
<li>
<p><strong>Structs</strong>: Memory usage is more predictable and generally larger since each member gets its own space.</p>
<p>Example:</p>
<pre><code class="language-c">struct Person {
    int age;   // 4 bytes
    float height;  // 4 bytes
};
// Total: 8 bytes (may include padding)
</code></pre>
</li>
<li>
<p><strong>Unions</strong>: Memory usage is more efficient in terms of space because all members share the same memory space. Only the largest member's size is used.</p>
<p>Example:</p>
<pre><code class="language-c">union Data {
    int i;    // 4 bytes
    float f;  // 4 bytes
    char c;   // 1 byte
};
// Total: 4 bytes (only the largest type's size is used)
</code></pre>
</li>
</ul>
<h3>3. <strong>Accessing Members</strong></h3>
<ul>
<li>
<p><strong>Structs</strong>: All members of a struct can be accessed simultaneously. You can modify or read any member of the struct at any time.</p>
<p>Example:</p>
<pre><code class="language-c">struct Person {
    int age;
    float height;
};

struct Person p = {25, 5.9};
printf("Age: %d, Height: %.2f\n", p.age, p.height);
</code></pre>
<ul>
<li>In the above example, both <code inline="">age</code> and <code inline="">height</code> can be accessed independently at the same time.</li>
</ul>
</li>
<li>
<p><strong>Unions</strong>: Only one member of the union can be used at a time, since they all share the same memory location. Modifying one member will affect the others because they overwrite each other in memory.</p>
<p>Example:</p>
<pre><code class="language-c">union Data {
    int i;
    float f;
    char c;
};

union Data d;
d.i = 10;  // Set the int value
printf("Integer: %d\n", d.i); // Output: Integer: 10

d.f = 3.14;  // Set the float value
printf("Float: %.2f\n", d.f);  // Output: Float: 3.14
printf("Integer: %d\n", d.i);  // Output: Integer: undefined (overwritten)
</code></pre>
<ul>
<li>In the above example, the value of <code inline="">i</code> is overwritten by the value of <code inline="">f</code>, because both are stored in the same memory space. You can only access the most recently assigned member.</li>
</ul>
</li>
</ul>
<h3>4. <strong>Use Cases</strong></h3>
<ul>
<li>
<p><strong>Structs</strong>: Structs are used when you need to group different types of data together, and each member should have its own storage. Each member can be accessed and modified independently. Structs are useful when you need to model objects or data structures with distinct attributes.</p>
<p><strong>Example use case</strong>: A <code inline="">Person</code> struct where you need to store the person's name, age, and height.</p>
</li>
<li>
<p><strong>Unions</strong>: Unions are used when you need to store different types of data, but only one type will be used at a time. They are memory efficient, especially when the size of the data types can vary and you only need to store one of them at any given moment.</p>
<p><strong>Example use case</strong>: A <code inline="">Data</code> union that can store either an integer, a floating-point number, or a character, but not all at once.</p>
</li>
</ul>
<h3>5. <strong>Example to Compare Struct vs. Union</strong></h3>
<h4>Struct:</h4>
<pre><code class="language-c">struct MyStruct {
    int a;       // 4 bytes
    float b;     // 4 bytes
};

struct MyStruct example = {5, 3.14};
printf("a: %d, b: %.2f\n", example.a, example.b);  // Access both members independently
</code></pre>
<ul>
<li>Memory used: 4 bytes for <code inline="">a</code> + 4 bytes for <code inline="">b</code> = 8 bytes (with possible padding).</li>
</ul>
<h4>Union:</h4>
<pre><code class="language-c">union MyUnion {
    int a;       // 4 bytes
    float b;     // 4 bytes
    char c;      // 1 byte
};

union MyUnion example;
example.a = 5;
printf("a: %d\n", example.a);
example.b = 3.14;
printf("b: %.2f\n", example.b);  // Overwrites the value of a
</code></pre>
<ul>
<li>Memory used: 4 bytes (only the largest member is allocated).</li>
</ul>
<h3>6. <strong>Key Differences at a Glance</strong></h3>

Feature | Struct | Union
-- | -- | --
Memory Allocation | Each member gets its own memory space. | All members share the same memory space.
Memory Size | Sum of the sizes of all members. | Size of the largest member.
Access to Members | All members can be accessed independently. | Only one member can be accessed at a time.
Use Case | When you need to store multiple data of different types independently. | When you need to store different types, but only one at a time.
Example Use | A struct representing a point with x and y coordinates. | A union for different types of data, such as int, float, or char.


<h3>Summary</h3>
<ul>
<li><strong>Structs</strong>: Best for grouping different data types that will be used together independently.</li>
<li><strong>Unions</strong>: Best for storing different types of data, but only one at a time, where memory usage efficiency is crucial.</li>
</ul>
<p>Each has its use case, and choosing between them depends on whether you need to store multiple values simultaneously (use a struct) or store different types in the same memory location (use a union).</p></body></html><!--EndFragment-->
</body>
</html>