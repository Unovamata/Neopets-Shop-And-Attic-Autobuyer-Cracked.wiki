# NeoBuyer+ AutoKQ Solver

<br><p align="center">
<b style="font-size:100px;">🔵🔵🔵 Images, Options, & Descriptions Subject to Change 🔵🔵🔵</b>
</p>
<p align="center">
<b style="font-size:100px;">🔵🔵🔵 Actual Values Removed 🔵🔵🔵</b>
</p><br>

> **Use the tool at your own risk, do not be greedy.** Research legitimate times and adjust settings based on your ping. Lower the extension's times if you lose out on too many items, but use the tool responsibly.

## AutoKQ Options

### Shop Wizard Settings

<p align="center">
  <img src="https://raw.githubusercontent.com/Unovamata/Neopets-Shop-And-Attic-Autobuyer-Cracked/main/Autobuyer/Wiki/AutoKQ/01-AutoKQ.png"/></p>

* **Enable Neon for Shop Wizard:** This feature combines Neopets Shop Wizard's searches into a single page.

* **Maximum Price to Insta-Buy an Item:** When the price of an item falls below this specified amount in a user's shop, the AutoKQ process will purchase that item without any further searches, minimizing the risk of Shop Wizard bans. If the AutoKQ process cannot find a price below this threshold, it will continue searching until an item's price is less than the specified amount or the number of resubmits per item has been reached. The SW AutoBuyer will always buy the cheapest item out of all searches. **If you want to disable this feature, set this value to 0.**

* **Maximum amount of NeoPoints to Spend on a Single Item:** This feature caps the amount of Neopoints spent on a single quest item. For example, the AutoKQ system will not immediately purchase an item priced at 999K Neopoints if that is the only result found while using the Shop Wizard. Instead, it will refresh the page to encounter lower prices.

* **Minimum Wait Time if Shop Wizard Banned:** Minimum wait time in milliseconds added to the Shop Wizard Ban time. If you were banned for 30 minutes, this time will be added to the AutoKQ's process wait duration before it resumes auto-pricing.

* **Maximum Wait Time if Shop Wizard Banned:** Maximum wait time in milliseconds added to the Shop Wizard Ban time. If you were banned for 30 minutes, this time will be added to the AutoKQ's process wait duration before it resumes auto-pricing.

* **Resubmits Per Item Approach:**
    * **Absolute:** The AutoPricer will always press the resubmit button (X) times for AutoPricing.
    * **Random:** The AutoPricer will generate a random number between (X) and (Y) to determine the amount of resubmits necessary for an item.

* **Minimum Random Resubmits per Item:** The minimum amount of resubmits an item will be put through in the Shop Wizard while the AutoKQ process is active.

* **Maximum Random Resubmits per Item:** The maximum amount of resubmits an item will be put through in the Shop Wizard while the AutoKQ process is active.

* **Minimum Cooldown per Action:** Minimum wait time in milliseconds between actions on the Shop Wizard page, including navigating to the Shop Wizard page to search for a new item, pressing the resubmit button, the cooldown before navigating to a user's page to purchase an item, etcetera.

* **Maximum Cooldown per Action:** Maximum wait time in milliseconds between actions in the Shop Wizard page.

* **Minimum Auto-Click 'Resubmit' Button:** Minimum wait time in milliseconds between "Resubmit" button clicks.

* **Maximum Auto-Click 'Resubmit' Button:** Maximum wait time in milliseconds between "Resubmit" button clicks.

* **Use a Blacklist of Items to not Buy:** Sometimes, Kitchen Quests will ask for absurdly expensive items. This setting allows you to skip quests automatically. However, you must wait until the current quest expires to start the next one.

* **Blacklist:** The list used to not buy items from the Shop Wizard. Enter one item per line. Its order is not relevant.

### Users Shops Settings

<p align="center">
  <img src="https://raw.githubusercontent.com/Unovamata/Neopets-Shop-And-Attic-Autobuyer-Cracked/main/Autobuyer/Wiki/AutoKQ/04-AutoKQ.png"/></p>

* **Remove Shop Layouts:** If enabled, the extension will remove ANY HTML or CSS layout changes on shop pages. This feature helps the AutoKQ process consistency. **However, this will affect all users' shops, including yours, regardless of whether the AutoKQ process is active.** This change is only visual, as it changes the structure of shop pages.


### Security Settings

<p align="center">
  <img src="https://raw.githubusercontent.com/Unovamata/Neopets-Shop-And-Attic-Autobuyer-Cracked/main/Autobuyer/Wiki/AutoKQ/05-AutoKQ.png"/></p>

* **Refresh Through Page Load Failures:** If Neopets' servers reject a request and the page fails to load, this feature will automatically refresh the page after a few seconds.

## AutoKQ Log

<p align="center">
  <img src="https://raw.githubusercontent.com/Unovamata/Neopets-Shop-And-Attic-Autobuyer-Cracked/main/Autobuyer/Wiki/AutoKQ/03-AutoKQ.png"/></p>

### Buttons
* **First Button:** If clicked, this button will make the table jump to the first page of the log entries.
* **Previous Button:** If clicked, this button will load the previous page of the log entries.
* **Next Button:** If clicked, this button will load the next page of the log entries.
* **Last Button:** If clicked, this button will make the table jump to the last page of the log entries.

### Log Elements
* **Account:** The account where the AutoKQ Process ran.
* **Date & Time:** The quest's acceptance and completion date.
* **Pet Name:** The Pet that benefited from the Kitchen Quest. This field only appears for stat prizes.
* **Prize:** The name of the prize acquired.
* **Type:** Only 3 prize types exist in Kitchen Quests: Stats, Items, or Neopoints.
* **JN:** If the prize was an item, this field will include a link to the JellyNeo database.

## AutoKQ Analytics

* **Prizes Obtained Today:** This chart displays the prizes obtained on the current date, sorted by Stat, Neopoint, and Item prizes from Kitchen Quests. 

* **Stats Obtained Today:** This chart shows the stat increases obtained on the current day, separated by Level, Hit Point, Strength, Defence, and Agility from Kitchen Quests. 

* **Prizes Obtained Distribution:** This chart displays all the prizes acquired from Kitchen Quests. It separates prizes by Level, Hit Point, Strength, Defence, and Agility. Also, it reveals the probability of gaining one specific stat in the distribution. 

* **Stat Obtained Distribution:** This chart presents all the stats acquired from Kitchen Quests. It classifies rewards by Stats, Neopoints, or Items obtained. Also, it reveals the probability of gaining one specific reward in the distribution. 

* **Stat Increases per Pet:** This chart details the stat increases obtained per pet while the Auto Kitchen Quest Solver process is active. It provides valuable insights into the progress of each pet. 

* **Prize Types Over Time:** This chart offers a monthly timeline of the prizes obtained from Kitchen Quests. It separates prizes by Stat, Neopoint, or Items and shows the number of rewards obtained per individual month of usage.

