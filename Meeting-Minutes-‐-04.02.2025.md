<html>
<body>
<!--StartFragment--><!-- x-tinymce/html --><h2>Minutes - 04/02/2025</h2>
<p></p>
<p><strong>Time</strong>: 1430-1500.</p>
<p><strong>Attendees</strong>: Kirsty Balfour, Sofiat Olaosebikan</p>
<p></p>
<h3>Progress Made 16</h3>
<ul>
<li>Added currency symbols to the pie chart labels</li>
<li>Tested the application with pseudo-real transactions, budget and savings goals
<ul>
<li>Errors found: was mixing up the miscellaneous categories that all had the same names but were of different transaction types. Fixed this by ensuring that the category retrieved in queries matched the needed name and needed transaction type.</li>
<li>Bank balance ambiguity: the total spent/income/saved field is slightly misleading as this value indicates the total of all time whereas the user may be expecting the total of that month. Changed label to be clearer on the time period the totals are over.</li>
<li>Bank Balance component doesn’t reload when moving between transaction pages: implemented the same fix used when this was an issue with the transaction-table component. ngOnChanges triggers the setup to be done again so that the values are updated.</li>
<li>Transaction display pages wouldn’t reload when the user was redirected from a different page. Due to the bank-balance component not refreshing it’s user information so was erroring when trying to access the current user id.</li>
</ul>
</li>
</ul>
<p><strong>Logged Time</strong></p>

Day | Date | Hours Spent | Total Hours | Progress Made
-- | -- | -- | -- | --
Tuesday | 28/01/2025 | 1700-1800 | 1 | Added currency symbol to pie chart labels
Wednesday |   |   |   |  
Thursday | 30/01/2025 | 2100-2300 | 2 | Added mock transactions data to the deployed app to test the application further.
Friday |   |   |   |  
Saturday |   |   |   |  
Sunday | 02/02/2025 | 1730-1800 | 0.5 | Fixed reloading error that stopped the transactions pages from loading anything when returning from a form.
Monday |   |   |   |  


<h3>Issues Discussed 16</h3>
<ul>
<li>Check ethics checklists for the evaluation</li>
</ul>
<h3>Objectives for the Next Week 16</h3>
<ul>
<li>Have started the evaluation</li>
</ul><!--EndFragment-->
</body>
</html>