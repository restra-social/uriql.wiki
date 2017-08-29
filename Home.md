### Welcome to the uriql wiki!

<p>
   The pattern of the URIQL Is inspired by <a href="http://www.hl7.org/fhir/search.html">FHIR Search Syntax</a>
   FHIR Search Framework following REST Architecture Is Rich enough to fit most of the Demand if you are designing URI
   for Search . 
</p>

<h3 class="self-link-parent"><span class="sectioncount">2.21.1.1<a name="2.21.1.1"> </a></span> Summary Table <a href="search.html#2.21.1.1" title="link to here" class="self-link"><img src="assets/images/link.svg" class="self-link" width="20" height="20"></a></h3>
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
   In addition, there is a special search parameter called <a href="#filter"><code>_filter</code></a> that allows for an alternative method of searching.
</p>
<p>
   Also, there is a single page that lists <a href="searchparameter-registry.html">all the search parameters</a>.
</p>
<h3 class="self-link-parent"><span class="sectioncount">2.21.1.2<a name="2.21.1.2"> </a></span> Introduction <a href="search.html#2.21.1.2" title="link to here" class="self-link"><img src="assets/images/link.svg" class="self-link" width="20" height="20"></a></h3>
<p>
   In the simplest case, a search is executed by performing a <code>GET</code> operation
   in the RESTful framework:
</p>
<pre> GET [base]/[type]?name=value&amp;...{&amp;_format=[mime-type]}}
</pre>
<p>
   For this RESTful search (see <a href="http.html#search">definition in RESTful API</a>), the parameters are a series
   of name=[value] pairs encoded in the URL or as an
   application/x-www-form-urlencoded submission for a POST:
</p>
<pre> POST  [base]/[type]/_search{?[parameters]{&amp;_format=[mime-type]}}
</pre>
<p>
   The server determines which of the set of resources it serves meet
   the specific criteria, and returns the results in the HTTP response
   as a <a href="bundle.html">bundle</a> which includes the resources
   that are the results of the search. Note that the <code>_format</code>
   parameter works for search <a href="http.html#mime-type">like for other interactions</a>.
</p>
<p>
   <a href="http.html#search">Search operations</a> are executed in one of three defined contexts that control which set of resources are being searched:
</p>
<ul>
   <li>A specified resource type: <code>GET [base]/[type]?parameter(s)</code></li>
   <li>A specified <a href="compartmentdefinition.html">compartment</a>, perhaps with a specified resource type in that compartment: <code>GET [base]/Patient/[id]/[type]?parameter(s)</code></li>
   <li>All resource types: <code>GET [base]?parameter(s)</code> (parameters common to all types only)</li>
</ul>
<p>
   Search operations can also be implemented in <a href="messaging.html#search">the messaging framework</a>.
</p>
<p>
   The server determines which of their resources meet the criteria
   contained in the search parameters as described below. However
   the server has the prerogative to return additional search results
   if it believes them to be relevant. Note: There is a
   special search for the most relevant context in which the
   search set is indeterminate: <a href="patient.html#mpi">Patient MPI Search</a>.
</p>
<p>
   Search using <code>GET</code> may include sensitive information in the search parameters.  Therefore,
   secure communications and endpoint management are recommended, see <a href="security.html#http">Security Communications</a>
</p>
