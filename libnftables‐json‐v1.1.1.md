Copied from nftables (https://git.netfilter.org/nftables)

<div id="header">
<h1>
libnftables-json(5) Manual Page
</h1>
<h2>NAME</h2>
<div class="sectionbody">
<p>libnftables-json -
   Supported JSON schema by libnftables
</p>
</div>
</div>
<div id="content">
<div class="sect1">
<h2 id="_synopsis">SYNOPSIS</h2>
<div class="sectionbody">
<div class="paragraph"><p><strong>{ "nftables": [</strong> <em>OBJECTS</em> <strong>] }</strong></p></div>
<div class="paragraph"><p><em>OBJECTS</em> := <em>LIST_OBJECTS</em> | <em>CMD_OBJECTS</em></p></div>
<div class="paragraph"><p><em>LIST_OBJECTS</em> := <em>LIST_OBJECT</em> [ <strong>,</strong> <em>LIST_OBJECTS</em> ]</p></div>
<div class="paragraph"><p><em>CMD_OBJECTS</em> := <em>CMD_OBJECT</em> [ <strong>,</strong> <em>CMD_OBJECTS</em> ]</p></div>
<div class="paragraph"><p><em>CMD_OBJECT</em> := <strong>{</strong> <em>CMD</em><strong>:</strong> <em>LIST_OBJECT</em> <strong>}</strong> | <em>METAINFO_OBJECT</em></p></div>
<div class="paragraph"><p><em>CMD</em> := <strong>"add"</strong> | <strong>"replace"</strong> | <strong>"create"</strong> | <strong>"insert"</strong> | <strong>"delete"</strong> |
         <strong>"list"</strong> | <strong>"reset"</strong> | <strong>"flush"</strong> | <strong>"rename"</strong></p></div>
<div class="paragraph"><p><em>LIST_OBJECT</em> := <em>TABLE</em> | <em>CHAIN</em> | <em>RULE</em> | <em>SET</em> | <em>MAP</em> | <em>ELEMENT</em> |
                 <em>FLOWTABLE</em> | <em>COUNTER</em> | <em>QUOTA</em> | <em>CT_HELPER</em> | <em>LIMIT</em> |
                 <em>METAINFO_OBJECT</em> | <em>CT_TIMEOUT</em> | <em>CT_EXPECTATION</em></p></div>
</div>
</div>
<div class="sect1">
<h2 id="_description">DESCRIPTION</h2>
<div class="sectionbody">
<div class="paragraph"><p>libnftables supports JSON formatted input and output. This is implemented as an
alternative frontend to the standard CLI syntax parser, therefore basic
behaviour is identical and, for (almost) any operation available in standard
syntax, there should be an equivalent one in JSON.</p></div>
<div class="paragraph"><p>JSON input may be provided in a single string as parameter to
<strong>nft_run_cmd_from_buffer()</strong> or in a file identified by the <em>filename</em> parameter
of the <strong>nft_run_cmd_from_filename()</strong> function.</p></div>
<div class="paragraph"><p>JSON output has to be enabled via the <strong>nft_ctx_output_set_json()</strong> function, turning
library standard output into JSON format. Error output remains unaffected.</p></div>
</div>
</div>
<div class="sect1">
<h2 id="_global_structure">GLOBAL STRUCTURE</h2>
<div class="sectionbody">
<div class="paragraph"><p>In general, any JSON input or output is enclosed in an object with a single
property named <em>nftables</em>. Its value is an array containing commands (for
input) or ruleset elements (for output).</p></div>
<div class="paragraph"><p>A command is an object with a single property whose name identifies the command.
Its value is a ruleset element - basically identical to output elements, apart
from certain properties which may be interpreted differently or are required
when output generally omits them.</p></div>
</div>
</div>
<div class="sect1">
<h2 id="_metainfo_object">METAINFO OBJECT</h2>
<div class="sectionbody">
<div class="paragraph"><p>In output, the first object in an <strong>nftables</strong> array is a special one containing
library information. Its content is as follows:</p></div>
<div class="verseblock">
<pre class="content"><strong>{ "metainfo": {
        "version":</strong> <em>STRING</em><strong>,
        "release_name":</strong> <em>STRING</em><strong>,
        "json_schema_version":</strong> <em>NUMBER</em>
<strong>}}</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>The values of <strong>version</strong> and <strong>release_name</strong> properties are equal to the package
version and release name as printed by <strong>nft -v</strong>. The value of the
<strong>json_schema_version</strong> property is an integer indicating the schema version.</p></div>
<div class="paragraph"><p>If supplied in library input, the parser will verify the <strong>json_schema_version</strong> value
to not exceed the internally hardcoded one (to make sure the given schema is
fully understood). In future, a lower number than the internal one may activate
compatibility mode to parse outdated and incompatible JSON input.</p></div>
</div>
</div>
<div class="sect1">
<h2 id="_command_objects">COMMAND OBJECTS</h2>
<div class="sectionbody">
<div class="paragraph"><p>The structure accepts an arbitrary amount of commands which are interpreted in
order of appearance. For instance, the following standard syntax input:</p></div>
<div class="listingblock">
<div class="content monospaced">
<pre>flush ruleset
add table inet mytable
add chain inet mytable mychain
add rule inet mytable mychain tcp dport 22 accept</pre>
</div></div>
<div class="paragraph"><p>translates into JSON as such:</p></div>
<div class="listingblock">
<div class="content monospaced">
<pre>{ "nftables": [
        { "flush": { "ruleset": null }},
        { "add": { "table": {
                        "family": "inet",
                        "name": "mytable"
        }}},
        { "add": { "chain": {
                        "family": "inet",
                        "table": "mytable",
                        "name": "mychain"
        }}},
        { "add": { "rule": {
                        "family": "inet",
                        "table": "mytable",
                        "chain": "mychain",
                        "expr": [
                                { "match": {
                                        "op": "==",
                                        "left": { "payload": {
                                                        "protocol": "tcp",
                                                        "field": "dport"
                                        }},
                                        "right": 22
                                }},
                                { "accept": null }
                        ]
        }}}
]}</pre>
</div></div>
<div class="sect2">
<h3 id="_add">ADD</h3>
<div class="verseblock">
<pre class="content"><strong>{ "add":</strong> <em>ADD_OBJECT</em> <strong>}</strong>

<em>ADD_OBJECT</em> := <em>TABLE</em> | <em>CHAIN</em> | <em>RULE</em> | <em>SET</em> | <em>MAP</em> | <em>ELEMENT</em> |
                <em>FLOWTABLE</em> | <em>COUNTER</em> | <em>QUOTA</em> | <em>CT_HELPER</em> | <em>LIMIT</em> |
                <em>CT_TIMEOUT</em> | <em>CT_EXPECTATION</em></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>Add a new ruleset element to the kernel.</p></div>
</div>
<div class="sect2">
<h3 id="_replace">REPLACE</h3>
<div class="verseblock">
<pre class="content"><strong>{ "replace":</strong> <em>RULE</em> <strong>}</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>Replace a rule. In <em>RULE</em>, the <strong>handle</strong> property is mandatory and identifies the
rule to be replaced.</p></div>
</div>
<div class="sect2">
<h3 id="_create">CREATE</h3>
<div class="verseblock">
<pre class="content"><strong>{ "create":</strong> <em>ADD_OBJECT</em> <strong>}</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>Identical to <strong>add</strong> command, but returns an error if the object already exists.</p></div>
</div>
<div class="sect2">
<h3 id="_insert">INSERT</h3>
<div class="verseblock">
<pre class="content"><strong>{ "insert":</strong> <em>RULE</em> <strong>}</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>This command is identical to <strong>add</strong> for rules, but instead of appending the rule
to the chain by default, it inserts at first position. If a <strong>handle</strong> or <strong>index</strong>
property is given, the rule is inserted before the rule identified by those
properties.</p></div>
</div>
<div class="sect2">
<h3 id="_delete">DELETE</h3>
<div class="verseblock">
<pre class="content"><strong>{ "delete":</strong> <em>ADD_OBJECT</em> <strong>}</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>Delete an object from the ruleset. Only the minimal number of properties
required to uniquely identify an object is generally needed in <em>ADD_OBJECT</em>. For
most ruleset elements, this is <strong>family</strong> and <strong>table</strong> plus either <strong>handle</strong> or
<strong>name</strong> (except rules since they don&#8217;t have a name).</p></div>
</div>
<div class="sect2">
<h3 id="_list">LIST</h3>
<div class="verseblock">
<pre class="content"><strong>{ "list":</strong> <em>LIST_OBJECT</em> <strong>}</strong>

<em>LIST_OBJECT</em> := <em>TABLE</em> | <em>TABLES</em> | <em>CHAIN</em> | <em>CHAINS</em> | <em>SET</em> | <em>SETS</em> |
                 <em>MAP</em> | <em>MAPS | COUNTER</em> | <em>COUNTERS</em> | <em>QUOTA</em> | <em>QUOTAS</em> |
                 <em>CT_HELPER</em> | <em>CT_HELPERS</em> | <em>LIMIT</em> | <em>LIMITS</em> | <em>RULESET</em> |
                 <em>METER</em> | <em>METERS</em> | <em>FLOWTABLE</em> | <em>FLOWTABLES</em> |
                 <em>CT_TIMEOUT</em> | <em>CT_EXPECTATION</em></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>List ruleset elements. The plural forms are used to list all objects of that
kind, optionally filtered by <strong>family</strong> and for some, also <strong>table</strong>.</p></div>
</div>
<div class="sect2">
<h3 id="_reset">RESET</h3>
<div class="verseblock">
<pre class="content"><strong>{ "reset":</strong> <em>RESET_OBJECT</em> <strong>}</strong>

<em>RESET_OBJECT</em> := <em>COUNTER</em> | <em>COUNTERS</em> | <em>QUOTA</em> | <em>QUOTAS</em> | <em>RULE</em> | <em>RULES</em> | <em>SET</em> | <em>MAP</em> | <em>ELEMENT</em></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>Reset state in suitable objects, i.e. zero their internal counter.</p></div>
</div>
<div class="sect2">
<h3 id="_flush">FLUSH</h3>
<div class="verseblock">
<pre class="content"><strong>{ "flush":</strong> <em>FLUSH_OBJECT</em> <strong>}</strong>

<em>FLUSH_OBJECT</em> := <em>TABLE</em> | <em>CHAIN</em> | <em>SET</em> | <em>MAP</em> | <em>METER</em> | <em>RULESET</em></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>Empty contents in given object, e.g. remove all chains from given <strong>table</strong> or
remove all elements from given <strong>set</strong>.</p></div>
</div>
<div class="sect2">
<h3 id="_rename">RENAME</h3>
<div class="verseblock">
<pre class="content"><strong>{ "rename":</strong> <em>CHAIN</em> <strong>}</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>Rename a chain. The new name is expected in a dedicated property named
<strong>newname</strong>.</p></div>
</div>
</div>
</div>
<div class="sect1">
<h2 id="_ruleset_elements">RULESET ELEMENTS</h2>
<div class="sectionbody">
<div class="sect2">
<h3 id="_table">TABLE</h3>
<div class="verseblock">
<pre class="content"><strong>{ "table": {
        "family":</strong> <em>STRING</em><strong>,
        "name":</strong> <em>STRING</em><strong>,
        "handle":</strong> <em>NUMBER</em><strong>,
        "flags":</strong> <em>TABLE_FLAGS</em>
<strong>}}</strong>

<em>TABLE_FLAGS</em> := <em>TABLE_FLAG</em> | <strong>[</strong> <em>TABLE_FLAG_LIST</em> <strong>]</strong>
<em>TABLE_FLAG_LIST</em> := <em>TABLE_FLAG</em> [<strong>,</strong> <em>TABLE_FLAG_LIST</em> ]
<em>TABLE_FLAG</em> := <strong>"dormant"</strong> | <strong>"owner"</strong> | <strong>"persist"</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>This object describes a table.</p></div>
<div class="dlist"><dl>
<dt class="hdlist1">
<strong>family</strong>
</dt>
<dd>
<p>
        The table&#8217;s family, e.g. <strong>"ip"</strong> or <strong>"ip6"</strong>.
</p>
</dd>
<dt class="hdlist1">
<strong>name</strong>
</dt>
<dd>
<p>
        The table&#8217;s name.
</p>
</dd>
<dt class="hdlist1">
<strong>handle</strong>
</dt>
<dd>
<p>
        The table&#8217;s handle. In input, it is used only in <strong>delete</strong> command as
        alternative to <strong>name</strong>.
</p>
</dd>
<dt class="hdlist1">
<strong>flags</strong>
</dt>
<dd>
<p>
        The table&#8217;s flags.
</p>
</dd>
</dl></div>
</div>
<div class="sect2">
<h3 id="_chain">CHAIN</h3>
<div class="verseblock">
<pre class="content"><strong>{ "chain": {
        "family":</strong> <em>STRING</em><strong>,
        "table":</strong> <em>STRING</em><strong>,
        "name":</strong> <em>STRING</em><strong>,
        "newname":</strong> <em>STRING</em><strong>,
        "handle":</strong> <em>NUMBER</em><strong>,
        "type":</strong> <em>STRING</em><strong>,
        "hook":</strong> <em>STRING</em><strong>,
        "prio":</strong> <em>NUMBER</em><strong>,
        "dev":</strong> <em>STRING</em><strong>,
        "policy":</strong> <em>STRING</em>
<strong>}}</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>This object describes a chain.</p></div>
<div class="dlist"><dl>
<dt class="hdlist1">
<strong>family</strong>
</dt>
<dd>
<p>
        The table&#8217;s family.
</p>
</dd>
<dt class="hdlist1">
<strong>table</strong>
</dt>
<dd>
<p>
        The table&#8217;s name.
</p>
</dd>
<dt class="hdlist1">
<strong>name</strong>
</dt>
<dd>
<p>
        The chain&#8217;s name.
</p>
</dd>
<dt class="hdlist1">
<strong>handle</strong>
</dt>
<dd>
<p>
        The chain&#8217;s handle. In input, it is used only in <strong>delete</strong> command as
        alternative to <strong>name</strong>.
</p>
</dd>
<dt class="hdlist1">
<strong>newname</strong>
</dt>
<dd>
<p>
        A new name for the chain, only relevant in the <strong>rename</strong> command.
</p>
</dd>
</dl></div>
<div class="paragraph"><p>The following properties are required for base chains:</p></div>
<div class="dlist"><dl>
<dt class="hdlist1">
<strong>type</strong>
</dt>
<dd>
<p>
        The chain&#8217;s type.
</p>
</dd>
<dt class="hdlist1">
<strong>hook</strong>
</dt>
<dd>
<p>
        The chain&#8217;s hook.
</p>
</dd>
<dt class="hdlist1">
<strong>prio</strong>
</dt>
<dd>
<p>
        The chain&#8217;s priority.
</p>
</dd>
<dt class="hdlist1">
<strong>dev</strong>
</dt>
<dd>
<p>
        The chain&#8217;s bound interface (if in the netdev family).
</p>
</dd>
<dt class="hdlist1">
<strong>policy</strong>
</dt>
<dd>
<p>
        The chain&#8217;s policy.
</p>
</dd>
</dl></div>
</div>
<div class="sect2">
<h3 id="_rule">RULE</h3>
<div class="verseblock">
<pre class="content"><strong>{ "rule": {
        "family":</strong> <em>STRING</em><strong>,
        "table":</strong> <em>STRING</em><strong>,
        "chain":</strong> <em>STRING</em><strong>,
        "expr": [</strong> <em>STATEMENTS</em> <strong>],
        "handle":</strong> <em>NUMBER</em><strong>,
        "index":</strong> <em>NUMBER</em><strong>,
        "comment":</strong> <em>STRING</em>
<strong>}}</strong>

<em>STATEMENTS</em> := <em>STATEMENT</em> [<strong>,</strong> <em>STATEMENTS</em> ]</pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>This object describes a rule. Basic building blocks of rules are statements.
Each rule consists of at least one.</p></div>
<div class="dlist"><dl>
<dt class="hdlist1">
<strong>family</strong>
</dt>
<dd>
<p>
        The table&#8217;s family.
</p>
</dd>
<dt class="hdlist1">
<strong>table</strong>
</dt>
<dd>
<p>
        The table&#8217;s name.
</p>
</dd>
<dt class="hdlist1">
<strong>chain</strong>
</dt>
<dd>
<p>
        The chain&#8217;s name.
</p>
</dd>
<dt class="hdlist1">
<strong>expr</strong>
</dt>
<dd>
<p>
        An array of statements this rule consists of. In input, it is used in
        <strong>add</strong>/<strong>insert</strong>/<strong>replace</strong> commands only.
</p>
</dd>
<dt class="hdlist1">
<strong>handle</strong>
</dt>
<dd>
<p>
        The rule&#8217;s handle. In <strong>delete</strong>/<strong>replace</strong> commands, it serves as an identifier
        of the rule to delete/replace. In <strong>add</strong>/<strong>insert</strong> commands, it serves as
        an identifier of an existing rule to append/prepend the rule to.
</p>
</dd>
<dt class="hdlist1">
<strong>index</strong>
</dt>
<dd>
<p>
        The rule&#8217;s position for <strong>add</strong>/<strong>insert</strong> commands. It is used as an alternative to
        <strong>handle</strong> then.
</p>
</dd>
<dt class="hdlist1">
<strong>comment</strong>
</dt>
<dd>
<p>
        Optional rule comment.
</p>
</dd>
</dl></div>
</div>
<div class="sect2">
<h3 id="_set_map">SET / MAP</h3>
<div class="verseblock">
<pre class="content"><strong>{ "set": {
        "family":</strong> <em>STRING</em><strong>,
        "table":</strong> <em>STRING</em><strong>,
        "name":</strong> <em>STRING</em><strong>,
        "handle":</strong> <em>NUMBER</em><strong>,
        "type":</strong> <em>SET_TYPE</em><strong>,
        "policy":</strong> <em>SET_POLICY</em><strong>,
        "flags": [</strong> <em>SET_FLAG_LIST</em> <strong>],
        "elem":</strong> <em>SET_ELEMENTS</em><strong>,
        "timeout":</strong> <em>NUMBER</em><strong>,
        "gc-interval":</strong> <em>NUMBER</em><strong>,
        "size":</strong> <em>NUMBER</em><strong>,
        "auto-merge":</strong> <em>BOOLEAN</em>
<strong>}}</strong>

<strong>{ "map": {
        "family":</strong> <em>STRING</em><strong>,
        "table":</strong> <em>STRING</em><strong>,
        "name":</strong> <em>STRING</em><strong>,
        "handle":</strong> <em>NUMBER</em><strong>,
        "type":</strong> <em>SET_TYPE</em><strong>,
        "map":</strong> <em>STRING</em><strong>,
        "policy":</strong> <em>SET_POLICY</em><strong>,
        "flags": [</strong> <em>SET_FLAG_LIST</em> <strong>],
        "elem":</strong> <em>SET_ELEMENTS</em><strong>,
        "timeout":</strong> <em>NUMBER</em><strong>,
        "gc-interval":</strong> <em>NUMBER</em><strong>,
        "size":</strong> <em>NUMBER</em><strong>,
        "auto-merge":</strong> <em>BOOLEAN</em>
<strong>}}</strong>

<em>SET_TYPE</em> := <em>STRING</em> | <strong>[</strong> <em>SET_TYPE_LIST</em> <strong>]</strong> | <strong>{ "typeof":</strong> <em>EXPRESSION</em> <strong>}</strong>
<em>SET_TYPE_LIST</em> := <em>STRING</em> [<strong>,</strong> <em>SET_TYPE_LIST</em> ]
<em>SET_POLICY</em> := <strong>"performance"</strong> | <strong>"memory"</strong>
<em>SET_FLAG_LIST</em> := <em>SET_FLAG</em> [<strong>,</strong> <em>SET_FLAG_LIST</em> ]
<em>SET_FLAG</em> := <strong>"constant"</strong> | <strong>"interval"</strong> | <strong>"timeout"</strong>
<em>SET_ELEMENTS</em> := <em>EXPRESSION</em> | <strong>[</strong> <em>EXPRESSION_LIST</em> <strong>]</strong>
<em>EXPRESSION_LIST</em> := <em>EXPRESSION</em> [<strong>,</strong> <em>EXPRESSION_LIST</em> ]</pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>These objects describe a named set or map. Maps are a special form of sets in
that they translate a unique key to a value.</p></div>
<div class="dlist"><dl>
<dt class="hdlist1">
<strong>family</strong>
</dt>
<dd>
<p>
        The table&#8217;s family.
</p>
</dd>
<dt class="hdlist1">
<strong>table</strong>
</dt>
<dd>
<p>
        The table&#8217;s name.
</p>
</dd>
<dt class="hdlist1">
<strong>name</strong>
</dt>
<dd>
<p>
        The set&#8217;s name.
</p>
</dd>
<dt class="hdlist1">
<strong>handle</strong>
</dt>
<dd>
<p>
        The set&#8217;s handle. For input, it is used in the <strong>delete</strong> command only.
</p>
</dd>
<dt class="hdlist1">
<strong>type</strong>
</dt>
<dd>
<p>
        The set&#8217;s datatype, see below.
</p>
</dd>
<dt class="hdlist1">
<strong>map</strong>
</dt>
<dd>
<p>
        Type of values this set maps to (i.e. this set is a map).
</p>
</dd>
<dt class="hdlist1">
<strong>policy</strong>
</dt>
<dd>
<p>
        The set&#8217;s policy.
</p>
</dd>
<dt class="hdlist1">
<strong>flags</strong>
</dt>
<dd>
<p>
        The set&#8217;s flags.
</p>
</dd>
<dt class="hdlist1">
<strong>elem</strong>
</dt>
<dd>
<p>
        Initial set element(s), see below.
</p>
</dd>
<dt class="hdlist1">
<strong>timeout</strong>
</dt>
<dd>
<p>
        Element timeout in seconds.
</p>
</dd>
<dt class="hdlist1">
<strong>gc-interval</strong>
</dt>
<dd>
<p>
        Garbage collector interval in seconds.
</p>
</dd>
<dt class="hdlist1">
<strong>size</strong>
</dt>
<dd>
<p>
        Maximum number of elements supported.
</p>
</dd>
<dt class="hdlist1">
<strong>auto-merge</strong>
</dt>
<dd>
<p>
        Automatic merging of adjacent/overlapping set elements in interval sets.
</p>
</dd>
</dl></div>
<div class="sect3">
<h4 id="_type">TYPE</h4>
<div class="paragraph"><p>The set type might be a string, such as <strong>"ipv4_addr"</strong>, an array
consisting of strings (for concatenated types) or a <strong>typeof</strong> object containing
an expression to extract the type from.</p></div>
</div>
<div class="sect3">
<h4 id="_elem">ELEM</h4>
<div class="paragraph"><p>A single set element might be given as string, integer or boolean value for
simple cases. If additional properties are required, a formal <strong>elem</strong> object may
be used.</p></div>
<div class="paragraph"><p>Multiple elements may be given in an array.</p></div>
</div>
</div>
<div class="sect2">
<h3 id="_element">ELEMENT</h3>
<div class="verseblock">
<pre class="content"><strong>{ "element": {
        "family":</strong> <em>STRING</em><strong>,
        "table":</strong> <em>STRING</em><strong>,
        "name":</strong> <em>STRING</em><strong>,
        "elem":</strong> <em>SET_ELEM</em>
<strong>}}</strong>

<em>SET_ELEM</em> := <em>EXPRESSION</em> | <strong>[</strong> <em>EXPRESSION_LIST</em> <strong>]</strong>
<em>EXPRESSION_LIST</em> := <em>EXPRESSION</em> [<strong>,</strong> <em>EXPRESSION</em> ]</pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>Manipulate element(s) in a named set.</p></div>
<div class="dlist"><dl>
<dt class="hdlist1">
<strong>family</strong>
</dt>
<dd>
<p>
        The table&#8217;s family.
</p>
</dd>
<dt class="hdlist1">
<strong>table</strong>
</dt>
<dd>
<p>
        The table&#8217;s name.
</p>
</dd>
<dt class="hdlist1">
<strong>name</strong>
</dt>
<dd>
<p>
        The set&#8217;s name.
</p>
</dd>
<dt class="hdlist1">
<strong>elem</strong>
</dt>
<dd>
<p>
        See elem property of set object.
</p>
</dd>
</dl></div>
</div>
<div class="sect2">
<h3 id="_flowtable">FLOWTABLE</h3>
<div class="verseblock">
<pre class="content"><strong>{ "flowtable": {
        "family":</strong> <em>STRING</em><strong>,
        "table":</strong> <em>STRING</em><strong>,
        "name":</strong> <em>STRING</em><strong>,
        "handle":</strong> <em>NUMBER</em><strong>,
        "hook":</strong> <em>STRING</em><strong>,
        "prio":</strong> <em>NUMBER</em><strong>,
        "dev":</strong> <em>FT_INTERFACE</em>
<strong>}}</strong>

<em>FT_INTERFACE</em> := <em>STRING</em> | <strong>[</strong> <em>FT_INTERFACE_LIST</em> <strong>]</strong>
<em>FT_INTERFACE_LIST</em> := <em>STRING</em> [<strong>,</strong> <em>STRING</em> ]</pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>This object represents a named flowtable.</p></div>
<div class="dlist"><dl>
<dt class="hdlist1">
<strong>family</strong>
</dt>
<dd>
<p>
        The table&#8217;s family.
</p>
</dd>
<dt class="hdlist1">
<strong>table</strong>
</dt>
<dd>
<p>
        The table&#8217;s name.
</p>
</dd>
<dt class="hdlist1">
<strong>name</strong>
</dt>
<dd>
<p>
        The flow table&#8217;s name.
</p>
</dd>
<dt class="hdlist1">
<strong>handle</strong>
</dt>
<dd>
<p>
        The flow table&#8217;s handle. In input, it is used by the <strong>delete</strong> command only.
</p>
</dd>
<dt class="hdlist1">
<strong>hook</strong>
</dt>
<dd>
<p>
        The flow table&#8217;s hook.
</p>
</dd>
<dt class="hdlist1">
<strong>prio</strong>
</dt>
<dd>
<p>
        The flow table&#8217;s priority.
</p>
</dd>
<dt class="hdlist1">
<strong>dev</strong>
</dt>
<dd>
<p>
        The flow table&#8217;s interface(s).
</p>
</dd>
</dl></div>
</div>
<div class="sect2">
<h3 id="_counter">COUNTER</h3>
<div class="verseblock">
<pre class="content"><strong>{ "counter": {
        "family":</strong> <em>STRING</em><strong>,
        "table":</strong> <em>STRING</em><strong>,
        "name":</strong> <em>STRING</em><strong>,
        "handle":</strong> <em>NUMBER</em><strong>,
        "packets":</strong> <em>NUMBER</em><strong>,
        "bytes":</strong> <em>NUMBER</em>
<strong>}}</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>This object represents a named counter.</p></div>
<div class="dlist"><dl>
<dt class="hdlist1">
<strong>family</strong>
</dt>
<dd>
<p>
        The table&#8217;s family.
</p>
</dd>
<dt class="hdlist1">
<strong>table</strong>
</dt>
<dd>
<p>
        The table&#8217;s name.
</p>
</dd>
<dt class="hdlist1">
<strong>name</strong>
</dt>
<dd>
<p>
        The counter&#8217;s name.
</p>
</dd>
<dt class="hdlist1">
<strong>handle</strong>
</dt>
<dd>
<p>
        The counter&#8217;s handle. In input, it is used by the <strong>delete</strong> command only.
</p>
</dd>
<dt class="hdlist1">
<strong>packets</strong>
</dt>
<dd>
<p>
        Packet counter value.
</p>
</dd>
<dt class="hdlist1">
<strong>bytes</strong>
</dt>
<dd>
<p>
        Byte counter value.
</p>
</dd>
</dl></div>
</div>
<div class="sect2">
<h3 id="_quota">QUOTA</h3>
<div class="verseblock">
<pre class="content"><strong>{ "quota": {
        "family":</strong> <em>STRING</em><strong>,
        "table":</strong> <em>STRING</em><strong>,
        "name":</strong> <em>STRING</em><strong>,
        "handle":</strong> <em>NUMBER</em><strong>,
        "bytes":</strong> <em>NUMBER</em><strong>,
        "used":</strong> <em>NUMBER</em><strong>,
        "inv":</strong> <em>BOOLEAN</em>
<strong>}}</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>This object represents a named quota.</p></div>
<div class="dlist"><dl>
<dt class="hdlist1">
<strong>family</strong>
</dt>
<dd>
<p>
        The table&#8217;s family.
</p>
</dd>
<dt class="hdlist1">
<strong>table</strong>
</dt>
<dd>
<p>
        The table&#8217;s name.
</p>
</dd>
<dt class="hdlist1">
<strong>name</strong>
</dt>
<dd>
<p>
        The quota&#8217;s name.
</p>
</dd>
<dt class="hdlist1">
<strong>handle</strong>
</dt>
<dd>
<p>
        The quota&#8217;s handle. In input, it is used by the <strong>delete</strong> command only.
</p>
</dd>
<dt class="hdlist1">
<strong>bytes</strong>
</dt>
<dd>
<p>
        Quota threshold.
</p>
</dd>
<dt class="hdlist1">
<strong>used</strong>
</dt>
<dd>
<p>
        Quota used so far.
</p>
</dd>
<dt class="hdlist1">
<strong>inv</strong>
</dt>
<dd>
<p>
        If true, match if the quota has been exceeded.
</p>
</dd>
</dl></div>
</div>
<div class="sect2">
<h3 id="_ct_helper">CT HELPER</h3>
<div class="verseblock">
<pre class="content"><strong>{ "ct helper": {
        "family":</strong> <em>STRING</em><strong>,
        "table":</strong> <em>STRING</em><strong>,
        "name":</strong> <em>STRING</em><strong>,
        "handle":</strong> <em>&#8230; '<strong>,
        "type":</strong> 'STRING</em><strong>,
        "protocol":</strong> <em>CTH_PROTO</em><strong>,
        "l3proto":</strong> <em>STRING</em>
<strong>}}</strong>

<em>CTH_PROTO</em> := <strong>"tcp"</strong> | <strong>"udp"</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>This object represents a named conntrack helper.</p></div>
<div class="dlist"><dl>
<dt class="hdlist1">
<strong>family</strong>
</dt>
<dd>
<p>
        The table&#8217;s family.
</p>
</dd>
<dt class="hdlist1">
<strong>table</strong>
</dt>
<dd>
<p>
        The table&#8217;s name.
</p>
</dd>
<dt class="hdlist1">
<strong>name</strong>
</dt>
<dd>
<p>
        The ct helper&#8217;s name.
</p>
</dd>
<dt class="hdlist1">
<strong>handle</strong>
</dt>
<dd>
<p>
        The ct helper&#8217;s handle. In input, it is used by the <strong>delete</strong> command only.
</p>
</dd>
<dt class="hdlist1">
<strong>type</strong>
</dt>
<dd>
<p>
        The ct helper type name, e.g. <strong>"ftp"</strong> or <strong>"tftp"</strong>.
</p>
</dd>
<dt class="hdlist1">
<strong>protocol</strong>
</dt>
<dd>
<p>
        The ct helper&#8217;s layer 4 protocol.
</p>
</dd>
<dt class="hdlist1">
<strong>l3proto</strong>
</dt>
<dd>
<p>
        The ct helper&#8217;s layer 3 protocol, e.g. <strong>"ip"</strong> or <strong>"ip6"</strong>.
</p>
</dd>
</dl></div>
</div>
<div class="sect2">
<h3 id="_limit">LIMIT</h3>
<div class="verseblock">
<pre class="content"><strong>{ "limit": {
        "family":</strong> <em>STRING</em><strong>,
        "table":</strong> <em>STRING</em><strong>,
        "name":</strong> <em>STRING</em><strong>,
        "handle":</strong> <em>NUMBER</em><strong>,
        "rate":</strong> <em>NUMBER</em><strong>,
        "per":</strong> <em>STRING</em><strong>,
        "burst":</strong> <em>NUMBER</em><strong>,
        "unit":</strong> <em>LIMIT_UNIT</em><strong>,
        "inv":</strong> <em>BOOLEAN</em>
<strong>}}</strong>

<em>LIMIT_UNIT</em> := <strong>"packets"</strong> | <strong>"bytes"</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>This object represents a named limit.</p></div>
<div class="dlist"><dl>
<dt class="hdlist1">
<strong>family</strong>
</dt>
<dd>
<p>
        The table&#8217;s family.
</p>
</dd>
<dt class="hdlist1">
<strong>table</strong>
</dt>
<dd>
<p>
        The table&#8217;s name.
</p>
</dd>
<dt class="hdlist1">
<strong>name</strong>
</dt>
<dd>
<p>
        The limit&#8217;s name.
</p>
</dd>
<dt class="hdlist1">
<strong>handle</strong>
</dt>
<dd>
<p>
        The limit&#8217;s handle. In input, it is used by the <strong>delete</strong> command only.
</p>
</dd>
<dt class="hdlist1">
<strong>rate</strong>
</dt>
<dd>
<p>
        The limit&#8217;s rate value.
</p>
</dd>
<dt class="hdlist1">
<strong>per</strong>
</dt>
<dd>
<p>
        Time unit to apply the limit to, e.g. <strong>"week"</strong>, <strong>"day"</strong>, <strong>"hour"</strong>, etc.
        If omitted, defaults to <strong>"second"</strong>.
</p>
</dd>
<dt class="hdlist1">
<strong>burst</strong>
</dt>
<dd>
<p>
        The limit&#8217;s burst value. If omitted, defaults to <strong>0</strong>.
</p>
</dd>
<dt class="hdlist1">
<strong>unit</strong>
</dt>
<dd>
<p>
        Unit of rate and burst values. If omitted, defaults to <strong>"packets"</strong>.
</p>
</dd>
<dt class="hdlist1">
<strong>inv</strong>
</dt>
<dd>
<p>
        If true, match if limit was exceeded. If omitted, defaults to <strong>false</strong>.
</p>
</dd>
</dl></div>
</div>
<div class="sect2">
<h3 id="_ct_timeout">CT TIMEOUT</h3>
<div class="verseblock">
<pre class="content"><strong>{ "ct timeout": {
        "family":</strong> <em>STRING</em><strong>,
        "table":</strong> <em>STRING</em><strong>,
        "name":</strong> <em>STRING</em><strong>,
        "handle":</strong> <em>NUMBER</em><strong>,
        "protocol":</strong> <em>CTH_PROTO</em><strong>,
        "state":</strong> <em>STRING</em><strong>,
        "value:</strong> <em>NUMBER</em><strong>,
        "l3proto":</strong> <em>STRING</em>
<strong>}}</strong>

<em>CTH_PROTO</em> := <strong>"tcp"</strong> | <strong>"udp"</strong> | <strong>"dccp"</strong> | <strong>"sctp"</strong> | <strong>"gre"</strong> | <strong>"icmpv6"</strong> | <strong>"icmp"</strong> | <strong>"generic"</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>This object represents a named conntrack timeout policy.</p></div>
<div class="dlist"><dl>
<dt class="hdlist1">
<strong>family</strong>
</dt>
<dd>
<p>
        The table&#8217;s family.
</p>
</dd>
<dt class="hdlist1">
<strong>table</strong>
</dt>
<dd>
<p>
        The table&#8217;s name.
</p>
</dd>
<dt class="hdlist1">
<strong>name</strong>
</dt>
<dd>
<p>
        The ct timeout object&#8217;s name.
</p>
</dd>
<dt class="hdlist1">
<strong>handle</strong>
</dt>
<dd>
<p>
        The ct timeout object&#8217;s handle. In input, it is used by <strong>delete</strong> command only.
</p>
</dd>
<dt class="hdlist1">
<strong>protocol</strong>
</dt>
<dd>
<p>
        The ct timeout object&#8217;s layer 4 protocol.
</p>
</dd>
<dt class="hdlist1">
<strong>state</strong>
</dt>
<dd>
<p>
        The connection state name, e.g. <strong>"established"</strong>, <strong>"syn_sent"</strong>, <strong>"close"</strong> or
        <strong>"close_wait"</strong>, for which the timeout value has to be updated.
</p>
</dd>
<dt class="hdlist1">
<strong>value</strong>
</dt>
<dd>
<p>
        The updated timeout value for the specified connection state.
</p>
</dd>
<dt class="hdlist1">
<strong>l3proto</strong>
</dt>
<dd>
<p>
        The ct timeout object&#8217;s layer 3 protocol, e.g. <strong>"ip"</strong> or <strong>"ip6"</strong>.
</p>
</dd>
</dl></div>
</div>
<div class="sect2">
<h3 id="_ct_expectation">CT EXPECTATION</h3>
<div class="verseblock">
<pre class="content"><strong>{ "ct expectation": {
        "family":</strong> <em>STRING</em><strong>,
        "table":</strong> <em>STRING</em><strong>,
        "name":</strong> <em>STRING</em><strong>,
        "handle":</strong> <em>NUMBER</em><strong>,
        "l3proto":</strong> <em>STRING</em>
        "protocol":* <em>CTH_PROTO</em><strong>,
        "dport":</strong> <em>NUMBER</em><strong>,
        "timeout:</strong> <em>NUMBER</em><strong>,
        "size:</strong> <em>NUMBER</em><strong>,
*}}</strong>

<em>CTH_PROTO</em> := <strong>"tcp"</strong> | <strong>"udp"</strong> | <strong>"dccp"</strong> | <strong>"sctp"</strong> | <strong>"gre"</strong> | <strong>"icmpv6"</strong> | <strong>"icmp"</strong> | <strong>"generic"</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>This object represents a named conntrack expectation.</p></div>
<div class="dlist"><dl>
<dt class="hdlist1">
<strong>family</strong>
</dt>
<dd>
<p>
        The table&#8217;s family.
</p>
</dd>
<dt class="hdlist1">
<strong>table</strong>
</dt>
<dd>
<p>
        The table&#8217;s name.
</p>
</dd>
<dt class="hdlist1">
<strong>name</strong>
</dt>
<dd>
<p>
        The ct expectation object&#8217;s name.
</p>
</dd>
<dt class="hdlist1">
<strong>handle</strong>
</dt>
<dd>
<p>
        The ct expectation object&#8217;s handle. In input, it is used by <strong>delete</strong> command only.
</p>
</dd>
<dt class="hdlist1">
<strong>l3proto</strong>
</dt>
<dd>
<p>
        The ct expectation object&#8217;s layer 3 protocol, e.g. <strong>"ip"</strong> or <strong>"ip6"</strong>.
</p>
</dd>
<dt class="hdlist1">
<strong>protocol</strong>
</dt>
<dd>
<p>
        The ct expectation object&#8217;s layer 4 protocol.
</p>
</dd>
<dt class="hdlist1">
<strong>dport</strong>
</dt>
<dd>
<p>
        The destination port of the expected connection.
</p>
</dd>
<dt class="hdlist1">
<strong>timeout</strong>
</dt>
<dd>
<p>
        The time in millisecond that this expectation will live.
</p>
</dd>
<dt class="hdlist1">
<strong>size</strong>
</dt>
<dd>
<p>
        The maximum count of expectations to be living in the same time.
</p>
</dd>
</dl></div>
</div>
</div>
</div>
<div class="sect1">
<h2 id="_statements">STATEMENTS</h2>
<div class="sectionbody">
<div class="paragraph"><p>Statements are the building blocks for rules. Each rule consists of at least
one.</p></div>
<div class="sect2">
<h3 id="_verdict">VERDICT</h3>
<div class="verseblock">
<pre class="content"><strong>{ "accept": null }</strong>
<strong>{ "drop": null }</strong>
<strong>{ "continue": null }</strong>
<strong>{ "return": null }</strong>
<strong>{ "jump": { "target": * <em>STRING</em> *}}</strong>
<strong>{ "goto": { "target": * <em>STRING</em> *}}</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>A verdict either terminates packet traversal through the current chain or
delegates to a different one.</p></div>
<div class="paragraph"><p><strong>jump</strong> and <strong>goto</strong> statements expect a target chain name.</p></div>
</div>
<div class="sect2">
<h3 id="_match">MATCH</h3>
<div class="verseblock">
<pre class="content"><strong>{ "match": {
        "left":</strong> <em>EXPRESSION</em><strong>,
        "right":</strong> <em>EXPRESSION</em><strong>,
        "op":</strong> <em>STRING</em>
<strong>}}</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>This matches the expression on left hand side (typically a packet header or packet meta
info) with the expression on right hand side (typically a constant value). If the
statement evaluates to true, the next statement in this rule is considered. If not,
processing continues with the next rule in the same chain.</p></div>
<div class="dlist"><dl>
<dt class="hdlist1">
<strong>left</strong>
</dt>
<dd>
<p>
        Left hand side of this match.
</p>
</dd>
<dt class="hdlist1">
<strong>right</strong>
</dt>
<dd>
<p>
        Right hand side of this match.
</p>
</dd>
<dt class="hdlist1">
<strong>op</strong>
</dt>
<dd>
<p>
        Operator indicating the type of comparison.
</p>
</dd>
</dl></div>
<div class="sect3">
<h4 id="_operators">OPERATORS</h4>
<div class="hdlist"><table>
<tr>
<td class="hdlist1">
<strong>==</strong>
<br>
</td>
<td class="hdlist2">
<p style="margin-top: 0;">
Equal
</p>
</td>
</tr>
<tr>
<td class="hdlist1">
<strong>!=</strong>
<br>
</td>
<td class="hdlist2">
<p style="margin-top: 0;">
Not equal
</p>
</td>
</tr>
<tr>
<td class="hdlist1">
<strong>&lt;</strong>
<br>
</td>
<td class="hdlist2">
<p style="margin-top: 0;">
Less than
</p>
</td>
</tr>
<tr>
<td class="hdlist1">
<strong>&gt;</strong>
<br>
</td>
<td class="hdlist2">
<p style="margin-top: 0;">
Greater than
</p>
</td>
</tr>
<tr>
<td class="hdlist1">
<strong>&#8656;</strong>
<br>
</td>
<td class="hdlist2">
<p style="margin-top: 0;">
Less than or equal to
</p>
</td>
</tr>
<tr>
<td class="hdlist1">
<strong>&gt;=</strong>
<br>
</td>
<td class="hdlist2">
<p style="margin-top: 0;">
Greater than or equal to
</p>
</td>
</tr>
<tr>
<td class="hdlist1">
<strong>in</strong>
<br>
</td>
<td class="hdlist2">
<p style="margin-top: 0;">
Perform a lookup, i.e. test if bits on RHS are contained in LHS value
</p>
</td>
</tr>
</table></div>
<div class="paragraph"><p>Unlike with the standard API, the operator is mandatory here. In the standard API,
a missing operator may be resolved in two ways, depending on the type of expression
on the RHS:</p></div>
<div class="ulist"><ul>
<li>
<p>
If the RHS is a bitmask or a list of bitmasks, the expression resolves into a
  binary operation with the inequality operator, like this: <em><span class="monospaced">LHS &amp; RHS != 0</span></em>.
</p>
</li>
<li>
<p>
In any other case, the equality operator is simply inserted.
</p>
</li>
</ul></div>
<div class="paragraph"><p>For the non-trivial first case, the JSON API supports the <strong>in</strong> operator.</p></div>
</div>
</div>
<div class="sect2">
<h3 id="_counter_2">COUNTER</h3>
<div class="verseblock">
<pre class="content"><strong>{ "counter": {
        "packets":</strong> <em>NUMBER</em><strong>,
        "bytes":</strong> <em>NUMBER</em>
<strong>}}</strong>

<strong>{ "counter":</strong> <em>STRING</em> <strong>}</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>This object represents a byte/packet counter. In input, no properties are
required. If given, they act as initial values for the counter.</p></div>
<div class="paragraph"><p>The first form creates an anonymous counter which lives in the rule it appears
in. The second form specifies a reference to a named counter object.</p></div>
<div class="dlist"><dl>
<dt class="hdlist1">
<strong>packets</strong>
</dt>
<dd>
<p>
        Packets counted.
</p>
</dd>
<dt class="hdlist1">
<strong>bytes</strong>
</dt>
<dd>
<p>
        Bytes counted.
</p>
</dd>
</dl></div>
</div>
<div class="sect2">
<h3 id="_mangle">MANGLE</h3>
<div class="verseblock">
<pre class="content"><strong>{ "mangle": {
        "key":</strong> <em>EXPRESSION</em><strong>,
        "value":</strong> <em>EXPRESSION</em>
<strong>}}</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>This changes the packet data or meta info.</p></div>
<div class="dlist"><dl>
<dt class="hdlist1">
<strong>key</strong>
</dt>
<dd>
<p>
        The packet data to be changed, given as an <strong>exthdr</strong>, <strong>payload</strong>, <strong>meta</strong>, <strong>ct</strong> or
        <strong>ct helper</strong> expression.
</p>
</dd>
<dt class="hdlist1">
<strong>value</strong>
</dt>
<dd>
<p>
        Value to change data to.
</p>
</dd>
</dl></div>
</div>
<div class="sect2">
<h3 id="_quota_2">QUOTA</h3>
<div class="verseblock">
<pre class="content"><strong>{ "quota": {
        "val":</strong> <em>NUMBER</em><strong>,
        "val_unit":</strong> <em>STRING</em><strong>,
        "used":</strong> <em>NUMBER</em><strong>,
        "used_unit":</strong> <em>STRING</em><strong>,
        "inv":</strong> <em>BOOLEAN</em>
<strong>}}</strong>

<strong>{ "quota":</strong> <em>STRING</em> <strong>}</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>The first form creates an anonymous quota which lives in the rule it appears in.
The second form specifies a reference to a named quota object.</p></div>
<div class="dlist"><dl>
<dt class="hdlist1">
<strong>val</strong>
</dt>
<dd>
<p>
        Quota value.
</p>
</dd>
<dt class="hdlist1">
<strong>val_unit</strong>
</dt>
<dd>
<p>
        Unit of <strong>val</strong>, e.g. <strong>"kbytes"</strong> or <strong>"mbytes"</strong>. If omitted, defaults to
        <strong>"bytes"</strong>.
</p>
</dd>
<dt class="hdlist1">
<strong>used</strong>
</dt>
<dd>
<p>
        Quota used so far. Optional on input. If given, serves as initial value.
</p>
</dd>
<dt class="hdlist1">
<strong>used_unit</strong>
</dt>
<dd>
<p>
        Unit of <strong>used</strong>. Defaults to <strong>"bytes"</strong>.
</p>
</dd>
<dt class="hdlist1">
<strong>inv</strong>
</dt>
<dd>
<p>
        If <strong>true</strong>, will match if quota was exceeded. Defaults to <strong>false</strong>.
</p>
</dd>
</dl></div>
</div>
<div class="sect2">
<h3 id="_limit_2">LIMIT</h3>
<div class="verseblock">
<pre class="content"><strong>{ "limit": {
        "rate":</strong> <em>NUMBER</em><strong>,
        "rate_unit":</strong> <em>STRING</em><strong>,
        "per":</strong> <em>STRING</em><strong>,
        "burst":</strong> <em>NUMBER</em><strong>,
        "burst_unit":</strong> <em>STRING</em><strong>,
        "inv":</strong> <em>BOOLEAN</em>
<strong>}}</strong>

<strong>{ "limit":</strong> <em>STRING</em> <strong>}</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>The first form creates an anonymous limit which lives in the rule it appears in.
The second form specifies a reference to a named limit object.</p></div>
<div class="dlist"><dl>
<dt class="hdlist1">
<strong>rate</strong>
</dt>
<dd>
<p>
        Rate value to limit to.
</p>
</dd>
<dt class="hdlist1">
<strong>rate_unit</strong>
</dt>
<dd>
<p>
        Unit of <strong>rate</strong>, e.g. <strong>"packets"</strong> or <strong>"mbytes"</strong>. Defaults to <strong>"packets"</strong>.
</p>
</dd>
<dt class="hdlist1">
<strong>per</strong>
</dt>
<dd>
<p>
        Denominator of <strong>rate</strong>, e.g. <strong>"week"</strong> or <strong>"minutes"</strong>.
</p>
</dd>
<dt class="hdlist1">
<strong>burst</strong>
</dt>
<dd>
<p>
        Burst value. Defaults to <strong>0</strong>.
</p>
</dd>
<dt class="hdlist1">
<strong>burst_unit</strong>
</dt>
<dd>
<p>
        Unit of <strong>burst</strong>, ignored if <strong>rate_unit</strong> is <strong>"packets"</strong>. Defaults to
        <strong>"bytes"</strong>.
</p>
</dd>
<dt class="hdlist1">
<strong>inv</strong>
</dt>
<dd>
<p>
        If <strong>true</strong>, matches if the limit was exceeded. Defaults to <strong>false</strong>.
</p>
</dd>
</dl></div>
</div>
<div class="sect2">
<h3 id="_fwd">FWD</h3>
<div class="verseblock">
<pre class="content"><strong>{ "fwd": {
        "dev":</strong> <em>EXPRESSION</em><strong>,
        "family":</strong> <em>FWD_FAMILY</em><strong>,
        "addr":</strong> <em>EXPRESSION</em>
<strong>}}</strong>

<em>FWD_FAMILY</em> := <strong>"ip"</strong> | <strong>"ip6"</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>Forward a packet to a different destination.</p></div>
<div class="dlist"><dl>
<dt class="hdlist1">
<strong>dev</strong>
</dt>
<dd>
<p>
        Interface to forward the packet on.
</p>
</dd>
<dt class="hdlist1">
<strong>family</strong>
</dt>
<dd>
<p>
        Family of <strong>addr</strong>.
</p>
</dd>
<dt class="hdlist1">
<strong>addr</strong>
</dt>
<dd>
<p>
        IP(v6) address to forward the packet to.
</p>
</dd>
</dl></div>
<div class="paragraph"><p>Both <strong>family</strong> and <strong>addr</strong> are optional, but if at least one is given, both must be present.</p></div>
</div>
<div class="sect2">
<h3 id="_notrack">NOTRACK</h3>
<div class="verseblock">
<pre class="content"><strong>{ "notrack": null }</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>Disable connection tracking for the packet.</p></div>
</div>
<div class="sect2">
<h3 id="_dup">DUP</h3>
<div class="verseblock">
<pre class="content"><strong>{ "dup": {
        "addr":</strong> <em>EXPRESSION</em><strong>,
        "dev":</strong> <em>EXPRESSION</em>
<strong>}}</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>Duplicate a packet to a different destination.</p></div>
<div class="dlist"><dl>
<dt class="hdlist1">
<strong>addr</strong>
</dt>
<dd>
<p>
        Address to duplicate packet to.
</p>
</dd>
<dt class="hdlist1">
<strong>dev</strong>
</dt>
<dd>
<p>
        Interface to duplicate packet on. May be omitted to not specify an
        interface explicitly.
</p>
</dd>
</dl></div>
</div>
<div class="sect2">
<h3 id="_network_address_translation">NETWORK ADDRESS TRANSLATION</h3>
<div class="verseblock">
<pre class="content"><strong>{ "snat": {
        "addr":</strong> <em>EXPRESSION</em><strong>,
        "family":</strong> <em>STRING</em><strong>,
        "port":</strong> <em>EXPRESSION</em><strong>,
        "flags":</strong> <em>FLAGS</em>
<strong>}}</strong>

<strong>{ "dnat": {
        "addr":</strong> <em>EXPRESSION</em><strong>,
        "family":</strong> <em>STRING</em><strong>,
        "port":</strong> <em>EXPRESSION</em><strong>,
        "flags":</strong> <em>FLAGS</em>
<strong>}}</strong>

<strong>{ "masquerade": {
        "port":</strong> <em>EXPRESSION</em><strong>,
        "flags":</strong> <em>FLAGS</em>
<strong>}}</strong>

<strong>{ "redirect": {
        "port":</strong> <em>EXPRESSION</em><strong>,
        "flags":</strong> <em>FLAGS</em>
<strong>}}</strong>

<em>FLAGS</em> := <em>FLAG</em> | <strong>[</strong> <em>FLAG_LIST</em> <strong>]</strong>
<em>FLAG_LIST</em> := <em>FLAG</em> [<strong>,</strong> <em>FLAG_LIST</em> ]
<em>FLAG</em> := <strong>"random"</strong> | <strong>"fully-random"</strong> | <strong>"persistent"</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>Perform Network Address Translation.</p></div>
<div class="dlist"><dl>
<dt class="hdlist1">
<strong>addr</strong>
</dt>
<dd>
<p>
        Address to translate to.
</p>
</dd>
<dt class="hdlist1">
<strong>family</strong>
</dt>
<dd>
<p>
        Family of <strong>addr</strong>, either <strong>ip</strong> or <strong>ip6</strong>. Required in <strong>inet</strong>
        table family.
</p>
</dd>
<dt class="hdlist1">
<strong>port</strong>
</dt>
<dd>
<p>
        Port to translate to.
</p>
</dd>
<dt class="hdlist1">
<strong>flags</strong>
</dt>
<dd>
<p>
        Flag(s).
</p>
</dd>
</dl></div>
<div class="paragraph"><p>All properties are optional and default to none.</p></div>
</div>
<div class="sect2">
<h3 id="_reject">REJECT</h3>
<div class="verseblock">
<pre class="content"><strong>{ "reject": {
        "type":</strong> <em>STRING</em><strong>,
        "expr":</strong> <em>EXPRESSION</em>
<strong>}}</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>Reject the packet and send the given error reply.</p></div>
<div class="dlist"><dl>
<dt class="hdlist1">
<strong>type</strong>
</dt>
<dd>
<p>
        Type of reject, either <strong>"tcp reset"</strong>, <strong>"icmpx"</strong>, <strong>"icmp"</strong> or <strong>"icmpv6"</strong>.
</p>
</dd>
<dt class="hdlist1">
<strong>expr</strong>
</dt>
<dd>
<p>
        ICMP code to reject with.
</p>
</dd>
</dl></div>
<div class="paragraph"><p>All properties are optional.</p></div>
</div>
<div class="sect2">
<h3 id="_set">SET</h3>
<div class="verseblock">
<pre class="content"><strong>{ "set": {
        "op":</strong> <em>STRING</em><strong>,
        "elem":</strong> <em>EXPRESSION</em><strong>,
        "set":</strong> <em>STRING</em>
<strong>}}</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>Dynamically add/update elements to a set.</p></div>
<div class="dlist"><dl>
<dt class="hdlist1">
<strong>op</strong>
</dt>
<dd>
<p>
        Operator on set, either <strong>"add"</strong> or <strong>"update"</strong>.
</p>
</dd>
<dt class="hdlist1">
<strong>elem</strong>
</dt>
<dd>
<p>
        Set element to add or update.
</p>
</dd>
<dt class="hdlist1">
<strong>set</strong>
</dt>
<dd>
<p>
        Set reference.
</p>
</dd>
</dl></div>
</div>
<div class="sect2">
<h3 id="_log">LOG</h3>
<div class="verseblock">
<pre class="content"><strong>{ "log": {
        "prefix":</strong> <em>STRING</em><strong>,
        "group":</strong> <em>NUMBER</em><strong>,
        "snaplen":</strong> <em>NUMBER</em><strong>,
        "queue-threshold":</strong> <em>NUMBER</em><strong>,
        "level":</strong> <em>LEVEL</em><strong>,
        "flags":</strong> <em>FLAGS</em>
<strong>}}</strong>

<em>LEVEL</em> := <strong>"emerg"</strong> | <strong>"alert"</strong> | <strong>"crit"</strong> | <strong>"err"</strong> | <strong>"warn"</strong> | <strong>"notice"</strong> |
           <strong>"info"</strong> | <strong>"debug"</strong> | <strong>"audit"</strong>

<em>FLAGS</em> := <em>FLAG</em> | <strong>[</strong> <em>FLAG_LIST</em> <strong>]</strong>
<em>FLAG_LIST</em> := <em>FLAG</em> [<strong>,</strong> <em>FLAG_LIST</em> ]
<em>FLAG</em> := <strong>"tcp sequence"</strong> | <strong>"tcp options"</strong> | <strong>"ip options"</strong> | <strong>"skuid"</strong> |
          <strong>"ether"</strong> | <strong>"all"</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>Log the packet.</p></div>
<div class="dlist"><dl>
<dt class="hdlist1">
<strong>prefix</strong>
</dt>
<dd>
<p>
        Prefix for log entries.
</p>
</dd>
<dt class="hdlist1">
<strong>group</strong>
</dt>
<dd>
<p>
        Log group.
</p>
</dd>
<dt class="hdlist1">
<strong>snaplen</strong>
</dt>
<dd>
<p>
        Snaplen for logging.
</p>
</dd>
<dt class="hdlist1">
<strong>queue-threshold</strong>
</dt>
<dd>
<p>
        Queue threshold.
</p>
</dd>
<dt class="hdlist1">
<strong>level</strong>
</dt>
<dd>
<p>
        Log level. Defaults to <strong>"warn"</strong>.
</p>
</dd>
<dt class="hdlist1">
<strong>flags</strong>
</dt>
<dd>
<p>
        Log flags.
</p>
</dd>
</dl></div>
<div class="paragraph"><p>All properties are optional.</p></div>
</div>
<div class="sect2">
<h3 id="_ct_helper_2">CT HELPER</h3>
<div class="verseblock">
<pre class="content"><strong>{ "ct helper":</strong> <em>EXPRESSION</em> <strong>}</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>Enable the specified conntrack helper for this packet.</p></div>
<div class="dlist"><dl>
<dt class="hdlist1">
<strong>ct helper</strong>
</dt>
<dd>
<p>
        CT helper reference.
</p>
</dd>
</dl></div>
</div>
<div class="sect2">
<h3 id="_meter">METER</h3>
<div class="verseblock">
<pre class="content"><strong>{ "meter": {
        "name":</strong> <em>STRING</em><strong>,
        "key":</strong> <em>EXPRESSION</em><strong>,
        "stmt":</strong> <em>STATEMENT</em>
<strong>}}</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>Apply a given statement using a meter.</p></div>
<div class="dlist"><dl>
<dt class="hdlist1">
<strong>name</strong>
</dt>
<dd>
<p>
        Meter name.
</p>
</dd>
<dt class="hdlist1">
<strong>key</strong>
</dt>
<dd>
<p>
        Meter key.
</p>
</dd>
<dt class="hdlist1">
<strong>stmt</strong>
</dt>
<dd>
<p>
        Meter statement.
</p>
</dd>
</dl></div>
</div>
<div class="sect2">
<h3 id="_queue">QUEUE</h3>
<div class="verseblock">
<pre class="content"><strong>{ "queue": {
        "num":</strong> <em>EXPRESSION</em><strong>,
        "flags":</strong> <em>FLAGS</em>
<strong>}}</strong>

<em>FLAGS</em> := <em>FLAG</em> | <strong>[</strong> <em>FLAG_LIST</em> <strong>]</strong>
<em>FLAG_LIST</em> := <em>FLAG</em> [<strong>,</strong> <em>FLAG_LIST</em> ]
<em>FLAG</em> := <strong>"bypass"</strong> | <strong>"fanout"</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>Queue the packet to userspace.</p></div>
<div class="dlist"><dl>
<dt class="hdlist1">
<strong>num</strong>
</dt>
<dd>
<p>
        Queue number.
</p>
</dd>
<dt class="hdlist1">
<strong>flags</strong>
</dt>
<dd>
<p>
        Queue flags.
</p>
</dd>
</dl></div>
</div>
<div class="sect2">
<h3 id="_verdict_map">VERDICT MAP</h3>
<div class="verseblock">
<pre class="content"><strong>{ "vmap": {
        "key":</strong> <em>EXPRESSION</em><strong>,
        "data":</strong> <em>EXPRESSION</em>
<strong>}}</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>Apply a verdict conditionally.</p></div>
<div class="dlist"><dl>
<dt class="hdlist1">
<strong>key</strong>
</dt>
<dd>
<p>
        Map key.
</p>
</dd>
<dt class="hdlist1">
<strong>data</strong>
</dt>
<dd>
<p>
        Mapping expression consisting of value/verdict pairs.
</p>
</dd>
</dl></div>
</div>
<div class="sect2">
<h3 id="_ct_count">CT COUNT</h3>
<div class="verseblock">
<pre class="content"><strong>{ "ct count": {
        "val":</strong> <em>NUMBER</em><strong>,
        "inv":</strong> <em>BOOLEAN</em>
<strong>}}</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>Limit the number of connections using conntrack.</p></div>
<div class="dlist"><dl>
<dt class="hdlist1">
<strong>val</strong>
</dt>
<dd>
<p>
        Connection count threshold.
</p>
</dd>
<dt class="hdlist1">
<strong>inv</strong>
</dt>
<dd>
<p>
        If <strong>true</strong>, match if <strong>val</strong> was exceeded. If omitted, defaults to
        <strong>false</strong>.
</p>
</dd>
</dl></div>
</div>
<div class="sect2">
<h3 id="_ct_timeout_2">CT TIMEOUT</h3>
<div class="verseblock">
<pre class="content"><strong>{ "ct timeout":</strong> <em>EXPRESSION</em> <strong>}</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>Assign connection tracking timeout policy.</p></div>
<div class="dlist"><dl>
<dt class="hdlist1">
<strong>ct timeout</strong>
</dt>
<dd>
<p>
        CT timeout reference.
</p>
</dd>
</dl></div>
</div>
<div class="sect2">
<h3 id="_ct_expectation_2">CT EXPECTATION</h3>
<div class="verseblock">
<pre class="content"><strong>{ "ct expectation":</strong> <em>EXPRESSION</em> <strong>}</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>Assign connection tracking expectation.</p></div>
<div class="dlist"><dl>
<dt class="hdlist1">
<strong>ct expectation</strong>
</dt>
<dd>
<p>
        CT expectation reference.
</p>
</dd>
</dl></div>
</div>
<div class="sect2">
<h3 id="_xt">XT</h3>
<div class="verseblock">
<pre class="content"><strong>{ "xt": {
        "type":</strong> <em>TYPENAME</em><strong>,
        "name":</strong> <em>STRING</em>
<strong>}}</strong>

<em>TYPENAME</em> := <strong>match</strong> | <strong>target</strong> | <strong>watcher</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>This represents an xt statement from xtables compat interface. It is a
fallback if translation is not available or not complete.</p></div>
<div class="paragraph"><p>Seeing this means the ruleset (or parts of it) were created by <strong>iptables-nft</strong>
and one should use that to manage it.</p></div>
<div class="paragraph"><p><strong>BEWARE:</strong> nftables won&#8217;t restore these statements.</p></div>
</div>
</div>
</div>
<div class="sect1">
<h2 id="_expressions">EXPRESSIONS</h2>
<div class="sectionbody">
<div class="paragraph"><p>Expressions are the building blocks of (most) statements. In their most basic
form, they are just immediate values represented as a JSON string, integer or
boolean type.</p></div>
<div class="sect2">
<h3 id="_immediates">IMMEDIATES</h3>
<div class="verseblock">
<pre class="content"><em>STRING</em>
<em>NUMBER</em>
<em>BOOLEAN</em></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>Immediate expressions are typically used for constant values. For strings, there
are two special cases:</p></div>
<div class="dlist"><dl>
<dt class="hdlist1">
<strong>@STRING</strong>
</dt>
<dd>
<p>
        The remaining part is taken as set name to create a set reference.
</p>
</dd>
<dt class="hdlist1">
<strong>\</strong>*
</dt>
<dd>
<p>
        Construct a wildcard expression.
</p>
</dd>
</dl></div>
</div>
<div class="sect2">
<h3 id="_lists">LISTS</h3>
<div class="verseblock">
<pre class="content"><em>ARRAY</em></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>List expressions are constructed by plain arrays containing of an arbitrary
number of expressions.</p></div>
</div>
<div class="sect2">
<h3 id="_concat">CONCAT</h3>
<div class="verseblock">
<pre class="content"><strong>{ "concat":</strong> <em>CONCAT</em> <strong>}</strong>

<em>CONCAT</em> := <strong>[</strong> <em>EXPRESSION_LIST</em> <strong>]</strong>
<em>EXPRESSION_LIST</em> := <em>EXPRESSION</em> [<strong>,</strong> <em>EXPRESSION_LIST</em> ]</pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>Concatenate several expressions.</p></div>
</div>
<div class="sect2">
<h3 id="_set_2">SET</h3>
<div class="verseblock">
<pre class="content"><strong>{ "set":</strong> <em>SET</em> <strong>}</strong>

<em>SET</em> := <em>EXPRESSION</em> | <strong>[</strong> <em>EXPRESSION_LIST</em> <strong>]</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>This object constructs an anonymous set. For mappings, an array of arrays with
exactly two elements is expected.</p></div>
</div>
<div class="sect2">
<h3 id="_map">MAP</h3>
<div class="verseblock">
<pre class="content"><strong>{ "map": {
        "key":</strong> <em>EXPRESSION</em><strong>,
        "data":</strong> <em>EXPRESSION</em>
<strong>}}</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>Map a key to a value.</p></div>
<div class="dlist"><dl>
<dt class="hdlist1">
<strong>key</strong>
</dt>
<dd>
<p>
        Map key.
</p>
</dd>
<dt class="hdlist1">
<strong>data</strong>
</dt>
<dd>
<p>
        Mapping expression consisting of value/target pairs.
</p>
</dd>
</dl></div>
</div>
<div class="sect2">
<h3 id="_prefix">PREFIX</h3>
<div class="verseblock">
<pre class="content"><strong>{ "prefix": {
        "addr":</strong> <em>EXPRESSION</em><strong>,
        "len":</strong> <em>NUMBER</em>
<strong>}}</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>Construct an IPv4 or IPv6 prefix consisting of address part in <strong>addr</strong> and prefix
length in <strong>len</strong>.</p></div>
</div>
<div class="sect2">
<h3 id="_range">RANGE</h3>
<div class="verseblock">
<pre class="content"><strong>{ "range": [</strong> <em>EXPRESSION</em> <strong>,</strong> <em>EXPRESSION</em> <strong>] }</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>Construct a range of values. The first array item denotes the lower boundary,
the second one the upper boundary.</p></div>
</div>
<div class="sect2">
<h3 id="_payload">PAYLOAD</h3>
<div class="verseblock">
<pre class="content"><strong>{ "payload": {
        "base":</strong> <em>BASE</em><strong>,
        "offset":</strong> <em>NUMBER</em><strong>,
        "len":</strong> <em>NUMBER</em>
<strong>}}</strong>

<strong>{ "payload": {
        "protocol":</strong> <em>STRING</em><strong>,
        "field":</strong> <em>STRING</em>
<strong>}}</strong>

<em>BASE</em> := <strong>"ll"</strong> | <strong>"nh"</strong> | <strong>"th"</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>Construct a payload expression, i.e. a reference to a certain part of packet
data. The first form creates a raw payload expression to point at a random
number (<strong>len</strong>) of bits at a certain offset (<strong>offset</strong>) from a given reference
point (<strong>base</strong>). The following <strong>base</strong> values are accepted:</p></div>
<div class="dlist"><dl>
<dt class="hdlist1">
<strong>"ll"</strong>
</dt>
<dd>
<p>
        The offset is relative to Link Layer header start offset.
</p>
</dd>
<dt class="hdlist1">
<strong>"nh"</strong>
</dt>
<dd>
<p>
        The offset is relative to Network Layer header start offset.
</p>
</dd>
<dt class="hdlist1">
<strong>"th"</strong>
</dt>
<dd>
<p>
        The offset is relative to Transport Layer header start offset.
</p>
</dd>
</dl></div>
<div class="paragraph"><p>The second form allows one to reference a field by name (<strong>field</strong>) in a named packet
header (<strong>protocol</strong>).</p></div>
</div>
<div class="sect2">
<h3 id="_exthdr">EXTHDR</h3>
<div class="verseblock">
<pre class="content"><strong>{ "exthdr": {
        "name":</strong> <em>STRING</em><strong>,
        "field":</strong> <em>STRING</em><strong>,
        "offset":</strong> <em>NUMBER</em>
<strong>}}</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>Create a reference to a field (<strong>field</strong>) in an IPv6 extension header (<strong>name</strong>).
<strong>offset</strong> is used only for <strong>rt0</strong> protocol.</p></div>
<div class="paragraph"><p>If the <strong>field</strong> property is not given, the expression is to be used as a header
existence check in a <strong>match</strong> statement with a boolean on the right hand side.</p></div>
</div>
<div class="sect2">
<h3 id="_tcp_option">TCP OPTION</h3>
<div class="verseblock">
<pre class="content"><strong>{ "tcp option": {
        "name":</strong> <em>STRING</em><strong>,
        "field":</strong> <em>STRING</em>
<strong>}}</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>Create a reference to a field (<strong>field</strong>) of a TCP option header (<strong>name</strong>).</p></div>
<div class="paragraph"><p>If the <strong>field</strong> property is not given, the expression is to be used as a TCP option
existence check in a <strong>match</strong> statement with a boolean on the right hand side.</p></div>
</div>
<div class="sect2">
<h3 id="_sctp_chunk">SCTP CHUNK</h3>
<div class="verseblock">
<pre class="content"><strong>{ "sctp chunk": {
        "name":</strong> <em>STRING</em><strong>,
        "field":</strong> <em>STRING</em>
<strong>}}</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>Create a reference to a field (<strong>field</strong>) of an SCTP chunk (<strong>name</strong>).</p></div>
<div class="paragraph"><p>If the <strong>field</strong> property is not given, the expression is to be used as an SCTP
chunk existence check in a <strong>match</strong> statement with a boolean on the right hand
side.</p></div>
</div>
<div class="sect2">
<h3 id="_dccp_option">DCCP OPTION</h3>
<div class="verseblock">
<pre class="content"><strong>{ "dccp option": {
        "type":</strong> <em>NUMBER</em>*
<strong>}}</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>Create a reference to a DCCP option (<strong>type</strong>).</p></div>
<div class="paragraph"><p>The expression is to be used as a DCCP option existence check in a <strong>match</strong>
statement with a boolean on the right hand side.</p></div>
</div>
<div class="sect2">
<h3 id="_meta">META</h3>
<div class="verseblock">
<pre class="content"><strong>{ "meta": {
        "key":</strong> <em>META_KEY</em>
<strong>}}</strong>

<em>META_KEY</em> := <strong>"length"</strong> | <strong>"protocol"</strong> | <strong>"priority"</strong> | <strong>"random"</strong> | <strong>"mark"</strong> |
              <strong>"iif"</strong> | <strong>"iifname"</strong> | <strong>"iiftype"</strong> | <strong>"oif"</strong> | <strong>"oifname"</strong> |
              <strong>"oiftype"</strong> | <strong>"skuid"</strong> | <strong>"skgid"</strong> | <strong>"nftrace"</strong> |
              <strong>"rtclassid"</strong> | <strong>"ibriport"</strong> | <strong>"obriport"</strong> | <strong>"ibridgename"</strong> |
              <strong>"obridgename"</strong> | <strong>"pkttype"</strong> | <strong>"cpu"</strong> | <strong>"iifgroup"</strong> |
              <strong>"oifgroup"</strong> | <strong>"cgroup"</strong> | <strong>"nfproto"</strong> | <strong>"l4proto"</strong> |
              <strong>"secpath"</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>Create a reference to packet meta data.</p></div>
</div>
<div class="sect2">
<h3 id="_rt">RT</h3>
<div class="verseblock">
<pre class="content"><strong>{ "rt": {
        "key":</strong> <em>RT_KEY</em><strong>,
        "family":</strong> <em>RT_FAMILY</em>
<strong>}}</strong>

<em>RT_KEY</em> := <strong>"classid"</strong> | <strong>"nexthop"</strong> | <strong>"mtu"</strong>
<em>RT_FAMILY</em> := <strong>"ip"</strong> | <strong>"ip6"</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>Create a reference to packet routing data.</p></div>
<div class="paragraph"><p>The <strong>family</strong> property is optional and defaults to unspecified.</p></div>
</div>
<div class="sect2">
<h3 id="_ct">CT</h3>
<div class="verseblock">
<pre class="content"><strong>{ "ct": {
        "key":</strong> <em>STRING</em><strong>,
        "family":</strong> <em>CT_FAMILY</em><strong>,
        "dir":</strong> <em>CT_DIRECTION</em>
<strong>}}</strong>

<em>CT_FAMILY</em> := <strong>"ip"</strong> | <strong>"ip6"</strong>
<em>CT_DIRECTION</em> := <strong>"original"</strong> | <strong>"reply"</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>Create a reference to packet conntrack data.</p></div>
<div class="paragraph"><p>Some CT keys do not support a direction. In this case, <strong>dir</strong> must not be
given.</p></div>
</div>
<div class="sect2">
<h3 id="_numgen">NUMGEN</h3>
<div class="verseblock">
<pre class="content"><strong>{ "numgen": {
        "mode":</strong> <em>NG_MODE</em><strong>,
        "mod":</strong> <em>NUMBER</em><strong>,
        "offset":</strong> <em>NUMBER</em>
<strong>}}</strong>

<em>NG_MODE</em> := <strong>"inc"</strong> | <strong>"random"</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>Create a number generator.</p></div>
<div class="paragraph"><p>The <strong>offset</strong> property is optional and defaults to 0.</p></div>
</div>
<div class="sect2">
<h3 id="_hash">HASH</h3>
<div class="verseblock">
<pre class="content"><strong>{ "jhash": {
        "mod":</strong> <em>NUMBER</em><strong>,
        "offset":</strong> <em>NUMBER</em><strong>,
        "expr":</strong> <em>EXPRESSION</em><strong>,
        "seed":</strong> <em>NUMBER</em>
<strong>}}</strong>

<strong>{ "symhash": {
        "mod":</strong> <em>NUMBER</em><strong>,
        "offset":</strong> <em>NUMBER</em>
<strong>}}</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>Hash packet data.</p></div>
<div class="paragraph"><p>The <strong>offset</strong> and <strong>seed</strong> properties are optional and default to 0.</p></div>
</div>
<div class="sect2">
<h3 id="_fib">FIB</h3>
<div class="verseblock">
<pre class="content"><strong>{ "fib": {
        "result":</strong> <em>FIB_RESULT</em><strong>,
        "flags":</strong> <em>FIB_FLAGS</em>
<strong>}}</strong>

<em>FIB_RESULT</em> := <strong>"oif"</strong> | <strong>"oifname"</strong> | <strong>"type"</strong>

<em>FIB_FLAGS</em> := <em>FIB_FLAG</em> | <strong>[</strong> <em>FIB_FLAG_LIST</em> <strong>]</strong>
<em>FIB_FLAG_LIST</em> := <em>FIB_FLAG</em> [<strong>,</strong> <em>FIB_FLAG_LIST</em> ]
<em>FIB_FLAG</em> := <strong>"saddr"</strong> | <strong>"daddr"</strong> | <strong>"mark"</strong> | <strong>"iif"</strong> | <strong>"oif"</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>Perform kernel Forwarding Information Base lookups.</p></div>
</div>
<div class="sect2">
<h3 id="_binary_operation">BINARY OPERATION</h3>
<div class="verseblock">
<pre class="content"><strong>{ "|": [</strong> <em>EXPRESSION</em><strong>,</strong> <em>EXPRESSIONS</em> <strong>] }</strong>
<strong>{ "^": [</strong> <em>EXPRESSION</em><strong>,</strong> <em>EXPRESSIONS</em> <strong>] }</strong>
<strong>{ "&amp;": [</strong> <em>EXPRESSION</em><strong>,</strong> <em>EXPRESSIONS</em> <strong>] }</strong>
<strong>{ "<span class="monospaced">&lt;&lt;</span>": [</strong> <em>EXPRESSION</em><strong>,</strong> <em>EXPRESSIONS</em> <strong>] }</strong>
<strong>{ "&gt;&gt;": [</strong> <em>EXPRESSION</em><strong>,</strong> <em>EXPRESSIONS</em> <strong>] }</strong>
<em>EXPRESSIONS</em> := <em>EXPRESSION</em> | <em>EXPRESSION</em><strong>,</strong> <em>EXPRESSIONS</em></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>All binary operations expect an array of at least two expressions, of which the
first element denotes the left hand side and the second one the right hand
side. Extra elements are accepted in the given array and appended to the term
accordingly.</p></div>
</div>
<div class="sect2">
<h3 id="_verdict_2">VERDICT</h3>
<div class="verseblock">
<pre class="content"><strong>{ "accept": null }</strong>
<strong>{ "drop": null }</strong>
<strong>{ "continue": null }</strong>
<strong>{ "return": null }</strong>
<strong>{ "jump": { "target":</strong> <em>STRING</em> <strong>}}</strong>
<strong>{ "goto": { "target":</strong> <em>STRING</em> <strong>}}</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>Same as the <strong>verdict</strong> statement, but for use in verdict maps.</p></div>
<div class="paragraph"><p><strong>jump</strong> and <strong>goto</strong> verdicts expect a target chain name.</p></div>
</div>
<div class="sect2">
<h3 id="_elem_2">ELEM</h3>
<div class="verseblock">
<pre class="content"><strong>{ "elem": {
        "val":</strong> <em>EXPRESSION</em><strong>,
        "timeout":</strong> <em>NUMBER</em><strong>,
        "expires":</strong> <em>NUMBER</em><strong>,
        "comment":</strong> <em>STRING</em>
<strong>}}</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>Explicitly set element object, in case <strong>timeout</strong>, <strong>expires</strong> or <strong>comment</strong> are
desired. Otherwise, it may be replaced by the value of <strong>val</strong>.</p></div>
</div>
<div class="sect2">
<h3 id="_socket">SOCKET</h3>
<div class="verseblock">
<pre class="content"><strong>{ "socket": {
        "key":</strong> <em>SOCKET_KEY</em>
<strong>}}</strong>

<em>SOCKET_KEY</em> := <strong>"transparent"</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>Construct a reference to packet&#8217;s socket.</p></div>
</div>
<div class="sect2">
<h3 id="_osf">OSF</h3>
<div class="verseblock">
<pre class="content"><strong>{ "osf": {
        "key":</strong> <em>OSF_KEY</em><strong>,
        "ttl":</strong> <em>OSF_TTL</em>
<strong>}}</strong>

<em>OSF_KEY</em> := <strong>"name"</strong>
<em>OSF_TTL</em> := <strong>"loose"</strong> | <strong>"skip"</strong></pre>
<div class="attribution">
</div></div>
<div class="paragraph"><p>Perform OS fingerprinting. This expression is typically used in the LHS of a <strong>match</strong>
statement.</p></div>
<div class="dlist"><dl>
<dt class="hdlist1">
<strong>key</strong>
</dt>
<dd>
<p>
        Which part of the fingerprint info to match against. At this point, only
        the OS name is supported.
</p>
</dd>
<dt class="hdlist1">
<strong>ttl</strong>
</dt>
<dd>
<p>
        Define how the packet&#8217;s TTL value is to be matched. This property is
        optional. If omitted, the TTL value has to match exactly. A value of <strong>loose</strong>
        accepts TTL values less than the fingerprint one. A value of <strong>skip</strong>
        omits TTL value comparison entirely.
</p>
</dd>
</dl></div>
</div>
</div>
</div>
</div>
<div id="footnotes"><hr></div>
<div id="footer">
<div id="footer-text">
Last updated
 2025-01-12 15:41:21 UTC
</div>
</div>