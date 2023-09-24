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
<th>Participate in Auction</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Actors/Users</strong></td>
<td>Buyer</td>
</tr>
<tr class="even">
<td colspan="2"><p><strong>Scenario/Description:</strong></p>
<ul>
<li><p>The buyer enters the auction page and scrolls through all the listings.</p></li>
<li><p>The buyer will be prompted to sign a waiver stating they cannot remove a bid, 5 minutes after placing it.</p></li>
<li><p>The buyer can place their bid on an item they like.</p></li>
<li><p>The buyer will be asked to provide a payment method and shipping address when making a bid.</p></li>
<li><p>If they win the auction, payment will be taken immediately.</p></li>
<li><p>The system will send a confirmation email of the bid.</p></li>
<li><p>The system will send an email if someone else outbids them.</p></li>
<li><p>The system will send an email if the auction ends, and if they won or not.</p></li>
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
<li><p>The buyer gets their item if they win the bid.</p></li>
<li><p>Buyers will have the option to keep their profile hidden as the winner of the auction.</p></li>
</ul></td>
</tr>
<tr class="odd">
<td colspan="2"><p><strong>Exception:</strong></p>
<ul>
<li><p>If the server disconnects during the bidding, then flush out the data from that bid and revert any changes.</p></li>
</ul></td>
</tr>
</tbody>
</table>
<p> SY </p>
</body>
</html>
