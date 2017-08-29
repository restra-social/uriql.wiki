### Welcome to the uriql wiki!

<p>
   The pattern of the URIQL Is inspired by <a href="http://www.hl7.org/fhir/search.html">FHIR Search Syntax</a>
   FHIR Search Framework following REST Architecture Is Rich enough to fit most of the Demand if you are designing URI
   for Search . 
</p>

<h3> Summary Table</h3>

<table class="grid">
   <tbody>
      <tr>
         <td><b>Search Parameter Types</b></td>
         <td><b>Parameters for all resources</b></td>
         <td><b>Search result parameters</b></td>
      </tr>
      <tr>
         <td>
            <a href="#number">Number</a><br>
            <a href="#date">Date/DateTime</a><br>
            <a href="#string">String</a><br>
            <a href="#token">Token</a><br>
            <a href="#reference">Reference</a><br>
            <a href="#composite">Composite</a><br>
            <a href="#quantity">Quantity</a><br>
            <a href="#uri">URI</a><br>
         </td>
         <td>
            <a href="#id"><code>_id</code></a><br>
            <a href="#lastUpdated"><code>_lastUpdated</code></a><br>
            <a href="#tag"><code>_tag</code></a><br>
            <a href="#profile"><code>_profile</code></a><br>
            <a href="#security"><code>_security</code></a><br>
            <a href="#text"><code>_text</code></a><br>
            <a href="#content"><code>_content</code></a><br>
            <a href="#list"><code>_list</code></a><br>
            <a href="#has"><code>_has</code></a><br>
            <a href="#_type"><code>_type</code></a><br>
            <a href="#query"><code>_query</code></a><br>
         </td>
         <td>
            <a href="#sort"><code>_sort</code></a><br>
            <a href="#count"><code>_count</code></a><br>
            <a href="#include"><code>_include</code></a><br>
            <a href="#revinclude"><code>_revinclude</code></a><br>
            <a href="#summary"><code>_summary</code></a><br>
            <a href="#elements"><code>_elements</code></a><br>
            <a href="#contained"><code>_contained</code></a><br>
            <a href="#containedType"><code>_containedType</code></a><br>
         </td>
      </tr>
   </tbody>
</table>
<p>
   In addition, there is a special search parameter called `_filter` that allows for an alternative method of searching.
</p>

<h3> Basic URI Structure </h3>
<p>
   In the simplest case, a search is executed by performing a `GET` operation in the RESTful framework:
</p>

```
GET [base]/[type]?name=value&amp;...{&amp;_format=[mime-type]}}
```
<p>
   This library takes the Query Part as input and returns you the generated N1QL Query that can be used to query JSON document in Couchbase
</p>
