</head>
<body>
<table>
<colgroup>
<col style="width: 17%" />
<col style="width: 82%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Use Case Title</strong></th>
<th>Create the Auction</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Actors/Users</strong></td>
<td>Seller</td>
</tr>
<tr class="even">
<td colspan="2"><p><strong>Scenario/Description:</strong></p>
<ul>
<li><p>The seller enters the auction creation page.</p></li>
<li><p>The seller will add the item to be auctioned.</p></li>
<li><p>The seller will add the starting bid and a time limit if they want.</p></li>
<li><p>The seller will post the auction.</p></li>
</ul></td>
</tr>
<tr class="odd">
<td colspan="2"><p><strong>Pre-condition:</strong></p>
<ul>
<li><p>The seller has set up the auction.</p></li>
</ul></td>
</tr>
<tr class="even">
<td colspan="2"><p><strong>Post-condition:</strong></p>
<ul>
<li><p>The seller will get email notification of every new bids.</p></li>
</ul></td>
</tr>
<tr class="odd">
<td colspan="2"><p><strong>Exception:</strong></p>
<ul>
<li><p>If the server disconnects during the creation, then flush out the data from that auction and revert any changes.</p></li>
</ul></td>
</tr>
</tbody>
</table>
<p> SY </P>
</body>
</html>