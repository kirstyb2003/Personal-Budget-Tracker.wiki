**Time**: 1430-1500.

**Attendees**: Kirsty Balfour, Sofiat Olaosebikan.

<html>
<body>
<!--StartFragment--><h3>Progress Made</h3>
<ul>
<li>Idea Generation:
<ul>
<li>Mobile app.</li>
<li>On initial set up:
<ul>
<li>Set your current balance.</li>
<li>Your known set outgoings each month.</li>
<li>Your known incomes each month.</li>
<li>Then calculates the difference for what you get every month.</li>
<li>Then give the user the choice to set how much they want/need to spend on each category a month?</li>
<li>Anything left over can then be put under savings/emergency fund.</li>
</ul>
</li>
<li>When using the app regularly:
<ul>
<li>Can enter incomes in certain categories:
<ul>
<li>Salary, Deposit, Gift, Moved Funds, etc.</li>
</ul>
</li>
<li>Can enter expenses in certain categories:
<ul>
<li>Food/Groceries, Transport, Eating Out, Entertainment, Fitness/Health, Going Out, Bills, Loans, etc.</li>
</ul>
</li>
<li>Can schedule when these incomes/expenses come into/leave the account</li>
<li>User can also add their own categories.</li>
</ul>
</li>
<li>Reports/Monitoring:
<ul>
<li>Can generate reports/charts for each category in each bank account; the same category across all bank accounts; or across all categories in each or all bank accounts.</li>
<li>These reports can be weekly, monthly or yearly.</li>
<li>Can also generate stats on where most of your money is spent to highlight areas that can be cut down.</li>
<li>Used to highlight if you’ve spent more on specific things or say your electricity bill has increased, etc.</li>
</ul>
</li>
<li>Financial goals:
<ul>
<li>Can either be in the form of a monthly budget or a savings goal, e.g.
<ul>
<li>I want to spend less than £50 a month on eating out</li>
<li>Or I want to put £100 this month into a savings account</li>
<li>Or I want to spend £20 less on clothes shopping this month than last month, etc.</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>Thoughts around the app spec:
<ul>
<li>Data should be stored persistently.
<ul>
<li>GDPR must be adhered to when storing this data.</li>
<li>Must be secure as it’s financial information.</li>
</ul>
</li>
</ul>
</li>
<li>Similar apps:
<ul>
<li>All apps below were found <a href="https://www.forbes.com/uk/advisor/banking/best-budgeting-apps/">here</a>.
<ul>
<li>GoodBudget
<ul>
<li>Budgets using ‘envelopes’ to imitate non-technological ways of budgeting with cash.</li>
</ul>
</li>
<li>Spending Tracker
<ul>
<li>Modelled like a notepad.</li>
<li>Has no kind of login, very basic.</li>
</ul>
</li>
<li>Monefy
<ul>
<li>Ability to add repeated expenses locked behind a paywall.</li>
<li>Can’t add new spending categories without paying.</li>
<li>Shows the categories your money is most spent in using a pie chart like model.</li>
<li>Need to pay to have any kind of login or synchronisation options.</li>
</ul>
</li>
<li>Fudget
<ul>
<li>Allows you to have multiple grouped budgets, rather than just tracking your spending e.g. have a section for each month/week.</li>
<li>Can star items you want to appear in multiple budgets e.g. monthly rent.</li>
<li>Doesn’t allow you to categorise income and spending, can only label each item.
<ul>
<li>Means there’s no data on your spending habits.</li>
</ul>
</li>
<li>Has limited charts</li>
</ul>
</li>
<li>Snoop
<ul>
<li>Lot more advanced and links directly to your bank account.</li>
<li>Also offers a savings account.</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
</ul>
<br>
<html>
<body>
<!--StartFragment--><p><strong>Logged Time</strong></p>

Day | Date | Hours Spent | Total Hours | Progress Made
-- | -- | -- | -- | --
Wednesday Afternoon |   |   |   |  
Thursday |   |   |   |  
Friday |   |   |   |  
Saturday |   |   |   |  
Sunday |   |   |   |  
Monday |   |   |   |  
Tuesday | 24/09/2024 | 1400-1830 | 4.5 hours | Dissertation LaTex Template setup, GitHub set up, beginnings of research, beginnings of app comparison.
Wednesday Morning | 25/09/2024 | 1300-1400 | 1 hour | Finalised initial app outline, prepared pre-meeting notes.
<!-- notionvc: 61190c4c-806d-4363-b767-e1a4a47dcd1c --><!--EndFragment-->
</body>
</html>

<br>
<h3>Questions</h3>
<ul>
<li>Mobile or web app?
<ul>
<li><i>Up to my discretion, leaning more towards a mobile app but have to think ahead in terms of deploying the app and also how likely I can implement the MVP in these technologies.</i></li>
</ul>
</li>
<li>Tech stack?
<ul>
<li>For mobile React Native or Flutter?
<ul>
<li>Python backend with postgreSQL database.</li>
<li><i>My choice but agreed this seemed like an appropriate choice.</i></li>
</ul>
</li>
<li>For web React with Python Django middleware?</li>
</ul>
</li>
<li>Questions around the outline:
<ul>
<li>Perhaps a further category, on top of expenses and incomes, for savings if money has been moved to a separate account? E.g. retirement funds, isa’s, savings accounts etc.
<ul>
<li><i>Liked this idea.</i></li>
</ul>
</li>
<li>Should categories be generated for the user with the option for them to add their own?
<ul>
<li><i>Liked this idea.</i></li>
</ul>
</li>
<li>Reports extended to weekly and yearly as well rather than just monthly?
<ul>
<li><i>Liked this idea.</i></li>
</ul>
</li>
<li>Perhaps generate reports that highlight spending in the specific categories?
<ul>
<li><i>Liked this idea.</i></li>
</ul>
</li>
<li>When saving is mentioned, is this money they’re putting away or savings as in areas of their life they’re cutting spending?
<ul>
<li><i>Meant more along the lines of putting money aside but likes the idea of highlighting areas where spending can be cut down.</i></li>
</ul>
</li>
<li>Should user data be stored locally or in a server?
<ul>
<li>I lean more towards the server method.</li>
<li><i>Agrees that a server is probably the best method for storing data persistently.</i></li>
</ul>
</li>
</ul>
</li>
<li>Extended ideas from the outline:
<ul>
<li>Automatic category assignment?
<ul>
<li><i>Nice idea but probably out of the scope of the MVP.</i></li>
</ul>
</li>
<li>Calculations on savings for periods of time based on the interest rate of the account they’re stored in?
<ul>
<li><i>Nice idea but probably out of the scope of the MVP.</i></li>
</ul>
</li>
<li>Being able to have multiple bank accounts in the app to organise spending/savings better?
<ul>
<li><i>Yes good idea and perhaps something to be part of the MVP.</i></li>
</ul>
</li>
<li>More advanced;
<ul>
<li>Track stock and shares accounts?
<ul>
<li>Would involve accessing stock information.</li>
<li><i>Probably in could have/won’t have.</i></li>
</ul>
</li>
<li>Connect actual bank accounts?
<ul>
<li><i>Probably in could have/won’t have.</i></li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>What works for you for this semester in terms of meetings?
<ul>
<li><i>Half-hour meetings at 1430 on Wednesdays works for us both.</i></li>
<li>Would you like the meeting notes sent to you?
<ul>
<li><i>Yes, put the meeting notes on the Moodle and GitHub Wiki and send them along in the pre-meeting email for the following week.</i></li>
</ul>
</li>
</ul>
</li>
<li>Logging hours? Is this still something to do?
<ul>
<li><i>Yes but more for my own benefit to ensure I’m spending enough time on my project.</i></li>
</ul>
</li>
<li>Would you like access to my GitHub repo?
<ul>
<li><i>Yes, I have sent an invite to this repo to Sofiat.</i></li>
</ul>
</li>
</ul>
<br>
<h3>Issues Discussed</h3>
<ul>
<li>Meeting notes:
<ul>
<li>Place on GitHub and send prior to the following meeting.</li>
</ul>
</li>
<li>Send an email ahead of meeting summarising what’s been done and what I need help with.
<ul>
<li>Send the previous meeting minutes in this email too.</li>
</ul>
</li>
</ul>
<h3>Objectives for the Next Week</h3>
<ul>
<li>Have a look at pocket guard &amp; YNAB budgeting apps.</li>
<li>Preliminary user survey to gather feedback on how and why people budget.</li>
<li>Compare existing budgeting apps.</li>
<li>Create a detailed list of product requirements.</li>
<li>Prioritise these into MoSCoW format.</li>
<li>Create a set timeline for the rest of the project.</li>
</ul>
<!-- notionvc: adc17da0-6fe4-4414-b49a-9928e42ca4e3 --><!--EndFragment-->
</body>