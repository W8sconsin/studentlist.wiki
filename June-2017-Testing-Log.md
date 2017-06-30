Please follow this basic template:
<p>Date - Branch checked.</p>
<p>Bugs found:</p>
<p>Issue(s) created?</p>
<p>Notes:</p>
-----------------------
<br>
<p>June 30, 2017 - Regression Test 1 posted in Trello.</p>
<p>Bugs found:N/A</p>
<p>Issue(s) created?N/A</p>
<p>Notes:Look through the test on Trello, leave comments.</p>
-----------------------
<br>
<p>June 16, 2017 - Master checked.</p>
<p>Bugs found: Bootstrap 4 is alpha., Angular v. jQuery</p>
<p>Issue created? Hold off until Tuesday's all-contributor meeting.</p>
<p>Notes:</p>
<p>Hello William,</p>
     <p>I was looking over the code last night.  I noticed you wanted to use Bootstrap 4.  Bootstrap 4 is currently in the alpha phase which makes using it as 'use it at your own risk'.  Selectors and other features may change from the beta to production releases.  If it does change, Bootstrap 4 code would have to be changed.  Internet Explorer 9 and below aren't supported by Bootstrap 4 yet.(IE somehow still lives)  I noticed there was an issue with Bootstrap 4 and you used plain CSS for the menu button.  I also noticed you were using JQuery and the menu didn't work, is there a reason why JQuery was used instead of making the menu bar function through Angular?  I found an article on this: <a href="https://medium.com/@ladyleet/popups-modals-and-navigation-using-angular-material-2-components-in-your-angular-2-project-faf510dbcdee">https://medium.com/@ladyleet/popups-modals-and-navigation-using-angular-material-2-components-in-your-angular-2-project-faf510dbcdee</a>.  </p>
<p>Thank you,</p>
<p>Richard</p>

<p>Hi Richard,
Do you have a Github account?  I will add you as a contributor.  Once you're added as a contributor; post information like this here: https://github.com/W8sconsin/studentlist/wiki/June-2017-Testing-Log  I'm going to copy our emails here, so that the whole group can follow what's going on.</p>
<p>Excellent catch!  I did not know that Bootstrap 4 was in alpha.  This code version was selected by one of our developers, and it got copied through a merge without scrutiny.  We will likely have to switch to another version.  This is great; our testing process is already working for us.  Good job!  We'll talk about this on Tuesday.</p>

<p>I think we all wish the IE would die :)</p>

<p>We are going to have jQuery and Angular in coexistence on this project.  jQuery is easy to develop and more people know it with while Angular is pretty hard and it's new for most everyone.  I think it's likely that we will follow this pattern on some components: jQuery first, then more and more Angular in later versions.</p>

<p>Thanks for your work!</p>
<p>- Bill</p>

----------------------
<br>
<pJune 10, 2017 - Master checked. </p>
Bugs found: Bootstrap 4.0 reference creates a console error.
Issue(s) created? Yes.
Notes: Bootstrap 4.0 created an error as pointed out by Jake when he cloaned the Master.  Researching the error indicates that there might need to be a Tether reference with Bootrap 4.0.  For now, Bill removed the Bootstrap references from the Master.  This fixed the bug as checked by Jake.

