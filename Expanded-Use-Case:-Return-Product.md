</head>
<body>
<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>Use Case Name:</strong> Return Product</td>
</tr>
<tr class="even">
<td><p><strong>Actor:</strong> User</p>
<p><strong>Scenario:</strong></p>
<ol type="1">
<li><p>User logs into their account on the website.</p></li>
<li><p>User clicks the “Return Product” button and opens the "Return Product" page.</p></li>
<li><p>System will give the user a form(in “Return Page) to fill up for making a request to return a product.</p></li>
<li><p>User inserts the product details, order details and receiving item details in the form.</p></li>
<li><p>User writes the comments about returning the product in a comment section of the form.</p></li>
<li><p>User clicks a button: “Send Return Product Request”.</p></li>
</ol>
<blockquote>
<p><strong>Exception:</strong> If the user doesn’t fill up all the details, the system will show a message.</p>
</blockquote>
<ol start="7" type="1">
<li><p>System confirms the return request and provides the user with instructions on how to proceed.</p></li>
<li><p>User prepares the product for returning by following the provided instructions.</p></li>
<li><p>User ships the product back to the designated return address or returns it to a physical store(based on the chosen return method).</p></li>
</ol>
<p>10. Once the returned product is received by the company, the system</p>
<p>will update the return status.</p>
<p><strong>Exception:</strong></p>
<p>1. If the user is not logged in, he cannot access the return product page.</p>
<p>The system should prompt the user to log in his user account or</p>
<p>create a user account.</p>
<p>2. If the product is not eligible for return(e.g. user is trying to return the</p>
<p>product after two days since receiving), the system should notify the user</p>
<p>and prevent him from proceeding with the return request.</p>
<p><strong>Precondition:</strong></p>
<p>1. User must need an account and must be logged into his account on the</p>
<p>website.</p>
<p>2. The user must have previously received the product they want to</p>
<p>return.</p>
<p><strong>Postcondition:</strong></p>
<p>1. The user's return request is submitted and recorded in the system.</p>
<p>2. System has approved the request and the user is provided with</p>
<p>instructions on how to return the product, including any return addresses.</p>
<p>3. The company has received product and the system updates the return</p>
<p>status accordingly.</p></td>
</tr>
</tbody>
</table>
<p> T </p>
</body>
</html>
