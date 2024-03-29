# NeoBuyer+ AutoPricer

<br><p align="center">
<b style="font-size:100px;">🔵🔵🔵 Images, Options, & Descriptions Subject to Change 🔵🔵🔵</b>
</p>
<p align="center">
<b style="font-size:100px;">🔵🔵🔵 Actual Values Removed 🔵🔵🔵</b>
</p><br>

> **Use the tool at your own risk, do not be greedy.** Research legitimate times and adjust settings based on your ping. Lower the Autobuyer's times if you lose out on too many items, but use the tool responsibly.

## AutoPricer Submenus

<p align="center">
  <img src="https://raw.githubusercontent.com/Unovamata/Neopets-Shop-And-Attic-Autobuyer-Cracked/main/Autobuyer/Wiki/AutoPricer/01-AutoPricer.png"/>
</p>

### Interfaces

* **Shop Stock:** If clicked, the extension displays the user's shop stock and all the options needed for the AutoPricing process. This data is non-volatile and can be modified based on the user's needs. The Shop Stock page will automatically calculate the total number of items in the shop and the total possible profit in stock. A user can select specific items to reprice or price its entire stock.

* **Options:** If clicked, the extension displays all the options that involve the AutoPricing process.

* **Analytics:** If clicked, the extension will parse Neopets' "Sales History" data and create a monthly profitability timeline to compare profit margins throughout time along other charts.

## Shop Stock's Options

<p align="center">
  <img src="https://github.com/Unovamata/Neopets-Shop-And-Attic-Autobuyer-Cracked/blob/main/Autobuyer/Wiki/AutoPricer/07-AutoPricer.png"/>
</p>

### AutoPricer Controllers

* **Load Shop Inventory:** If clicked, the extension will open a window and redirect the user to the user's "Shop Stock" page. Furthermore, the extension will parse and load all the user's stock into the extension for later processing.

* **Start AutoPricing:** If clicked, the AutoPricer process starts, and the extension will open a window and redirect the user to the Shop Wizard page, where the AutoPricer process will read and parse the data found by the Shop Wizard. Whenever this process is active, the extension hides the options "Load Shop Inventory" and "Submit Prices," as these features can generate conflicts while pricing the user's shop.

* **Cancel AutoPricer:** If clicked, the extension cancels the AutoPricer process if active.

* **Submit Prices:** If clicked, the extension will open a window and redirect the user to its Shop Stock page. After that, the extension will automatically type and price the data parsed in the stages before submission. If enabled, the AutoPricer will submit the user's PIN. If your Neopets account possesses a PIN, provide this information to the extension if possible.

### Check Items

* **Check All:** Checks all items for AutoPricing. When checked, the items' rows turn green.

* **Check Priced:** Checks all **priced** items for AutoPricing. When checked, the items' rows turn green.

* **Check Unpriced:** Checks all **unpriced** items for AutoPricing. When checked, the items' rows turn green.

* **Check Updated:** Checks all **updated** items during the last AutoPricing session. For example, if you priced a Negg in your last session while all other items in your Shop Stock are **unchecked**, the extension will check the Negg only, as it was the only item in the AutoPricing batch. When checked, the items' rows turn green.

### Uncheck Items

* **Uncheck All:** Unchecks all items for AutoPricing. When unchecked, the items' rows turn either white or gray.

* **Uncheck Priced:** Unchecks all **priced** items for AutoPricing. When unchecked, the items' rows turn either white or gray.

* **Uncheck Unpriced:** Unchecks all **unpriced** items for AutoPricing. When unchecked, the items' rows turn either white or gray.

* **Uncheck Updated:** Unchecks all **updated** items during the last AutoPricing session. For example, if you priced a Negg in your last session while all other items in your Shop Stock are **checked**, the extension will uncheck the Negg only, as it was the only item in the AutoPricing batch. When unchecked, the items' rows turn either white or gray.

### Shop Inventory

<p align="center">
  <img src="https://raw.githubusercontent.com/Unovamata/Neopets-Shop-And-Attic-Autobuyer-Cracked/main/Autobuyer/Wiki/AutoPricer/02-AutoPricer.png"/>
</p>

* **ID:** This entry equates to the item's index in the local Shop Inventory database of the extension. NeoBuyer+ utilizes this value to call the message into the AutoPricer process. Do not modify these values.

* **Name:** The item name of the object to price.

* **Stock:** The number of items of the same class in stock in the user's Shop Stock.

* **Price:** This field refers to the current price of a specific item in the user's Shop Stock or the price parsed by the AutoPricer process while using the Shop Wizard.

* **Should be Priced?:** Specifies to the AutoPricer process whether the item should be AutoPriced. This checkbox can change values while AutoPricing to modify the AutoPricer's behavior while running the script.

* **JN:** If clicked, this shortcut will create a new tab, redirecting the user to JellyNeo's database based on a specific row of the database.

## AutoPricer Settings

<p align="center">
  <img src="https://raw.githubusercontent.com/Unovamata/Neopets-Shop-And-Attic-Autobuyer-Cracked/main/Autobuyer/Wiki/AutoPricer/03-AutoPricer.png"/>
</p>

* **Enable Turbo Mode:** Turbo mode enables the AutoPricer to skip multiple wait times that mimick human behavior more closely.

* **Enable Neon for Shop Wizard:** This feature combines Neopets Shop Wizard's searches into a single page.

* **Pricing Type:** Select an algorithm that matches the pricing style you want for your shop. This is designed to mimic human pricing in the player's shop.

    * **Percentage:** The AutoPricer will subtract the price by a certain percentage (X%) from the lowest price found in the Shop Wizard.

    * **Absolute:**: The AutoPricer will subtract a specific amount (X) from the lowest price found in the Shop Wizard.

    * **Random:**: The AutoPricer will randomly choose to subtract either a percentage (X%) or a specific amount (X) from the lowest price found in the Shop Wizard.

* **Random Pricing Percentages:** If enabled, the AutoPricer will subtract a random percentage to price the items in your shop. This percentage will be between a minimum and maximum number.

* **Percentage Pricing Algorithm Type:** Choose how you want to format your shop's prices:

    * **Zeroes:** Prices end with zeroes; Lowest price XX,290 becomes XX,000.

    * **Nines:** Prices end with nines; Lowest price XX,290 becomes XX,999.

    * **Unchanged:** Prices stay the same, minus X%; Lowest Price = Price - Price Percentage.

    * **Random:** Prices formatted randomly using the above methods.

* **Fixed Pricing Percentage:** The percentage subtracted from the item's lowest price. This option is only visible when the "Random Pricing Percentages" is disabled.

* **Minimum Pricing Percentage:** The minimum random percentage range subtracted from the item's lowest price. This option is only visible when the "Random Pricing Percentages" is enabled.

* **Maximum Pricing Percentage:** The maximum random percentage range subtracted from the item's lowest price. This option is only visible when the "Random Pricing Percentages" is enabled.

* **Absolute Pricing Algorithm Type:** Choose how you want to format your shop's prices:

    * **True Absolute:** Subtract a fixed amount from the lowest Shop Wizard price; Lowest Price = Price - X.

    * **Random Absolute:** Subtract a randomly chosen amount from a range of numbers from the lowest Shop Wizard price; Lowest Price = Price - (Random X).

    * **Random:** Prices formatted randomly using the above methods.

* **Fixed Neopoint Pricing Subtraction:** The fixed amount subtracted from the item's lowest price. This option is only visible when the "Absolute Pricing Algorithm Type" equal to "True Absolute" or "Random".

* **Minimum Neopoint Pricing Subtraction:** The minimum fixed random amount range subtracted from the item's lowest price. This option is only visible when the "Absolute Pricing Algorithm Type" equal to "Random Absolute" or "Random".

* **Maximum Neopoint Pricing Subtraction:** The maximum fixed random amount range subtracted from the item's lowest price. This option is only visible when the "Absolute Pricing Algorithm Type" equal to "Random Absolute" or "Random".

## Shop Wizard Settings

<p align="center">
  <img src="https://raw.githubusercontent.com/Unovamata/Neopets-Shop-And-Attic-Autobuyer-Cracked/main/Autobuyer/Wiki/AutoPricer/04-AutoPricer.png"/>
</p>

* **Check if Shop Owners are Frozen:** If enabled, this feature ensures that when AutoPricing, the AutoPricer will select a user actively playing the game, resulting in more competitive pricing. This is particularly beneficial because frozen shops often contain stock with outdated prices, leading to potential profit loss.

* **Minimum Wait Time if Shop Wizard Banned:** Minimum wait time in milliseconds added to the Shop Wizard Ban time. If you were banned for 30 minutes, this time will be added to the AutoPricer's wait duration before it resumes AutoPricing.

* **Maximum Wait Time if Shop Wizard Banned:** Maximum wait time in milliseconds added to the Shop Wizard Ban time. If you were banned for 30 minutes, this time will be added to the AutoPricer's wait duration before it resumes AutoPricing.

* **Minimum Wait Cooldown per Refresh:** Minimum wait time in milliseconds between refreshes every time the AutoPricer navigates to the Shop Wizard page. This option is only visible when the "Turbo Mode" is disabled.

* **Maximum Wait Cooldown per Refresh:** Maximum wait time in milliseconds between refreshes every time the AutoPricer navigates to the Shop Wizard page. This option is only visible when the "Turbo Mode" is disabled.

* **Resubmits Per Item Approach:** Select an algorithm that will handle the amount of resubmits sent to Neopets' servers.
    * Absolute: The AutoPricer will always press the resubmit button (X) times for AutoPricing.
    * Random: The AutoPricer will generate a random number between (X) and (Y) to determine the amount of resubmits necessary for an item.

* **Minimum Random Resubmits per Item:** The minimum amount of resubmits an item will be put through in the Shop Wizard while AutoPricing.

* **Maximum Random Resubmits per Item:** The maximum amount of resubmits an item will be put through in the Shop Wizard while AutoPricing.

* **Absolute AutoPricer Resubmits per Item:** The amount of times the AutoPricer process must press the "Resubmit" button.

* **Minimum Auto-Click 'Resubmit' Button:** Minimum wait time in milliseconds between "Resubmit" button clicks.

* **Maximum Auto-Click 'Resubmit' Button:** Maximum wait time in milliseconds between "Resubmit" button clicks.

* **Minimum Auto-Click 'New Search' Button:** Minimum wait time in milliseconds to start a "New Search" after the pricing actions are complete. This option is only visible when the "Turbo Mode" is disabled.

* **Maximum Auto-Click 'New Search' Button:** Maximum wait time in milliseconds to start a "New Search" after the pricing actions are complete. This option is only visible when the "Turbo Mode" is disabled.

* **Use a Blacklist of Items to not AutoPrice:** This blacklist skips items with names that match the entries in the list. This is helpful for avoiding incorrect pricing of items with similar names to others.

* **Blacklist:** The list used to not AutoPrice items with the Shop Wizard. Enter one item per line. Its order is not relevant.

## Shop Stock Page Settings

<p align="center">
  <img src="https://github.com/Unovamata/Neopets-Shop-And-Attic-Autobuyer-Cracked/blob/main/Autobuyer/Wiki/AutoPricer/05-AutoPricer.png"/>
</p>

* **Submit Prices Automatically After AutoPricing Stock:** If you enable this option, the AutoPricing process will submit automatically all the stock prices to the player's shop after a certain cooldown.

* **Import Shop Sales History for Analyitics Processing:** If you enable this option, the AutoPricing process will extract automatically all your Sales History data. This is useful to visually quantify the performance of the AutoBuyer throughout time.
    * This process runs every time you load your shop inventory if activated.
    * If you utilize the AutoBuyer process across multiple accounts, the analytics results will merge if you use this specific instance of the extension.
    * Your sales history remains stored in the extension even if you delete it from Neopets' servers.
    * You can delete your sales history in the Analytics tab by selecting "Delete Shop History Data."
    * Your sales history will not be exported to your configuration preset if you do not want to. This can be configured in the "Export Configuration Presets" menu.

* **Minimum Shop Page Navigation Time:** Minimum wait time in milliseconds the AutoPricer navigates to the Player's Shop page for automatic price submission. This option is only visible when the "Turbo Mode" is disabled.

* **Maximum Shop Page Navigation Time:** Maximum wait time in milliseconds the AutoPricer navigates to the Player's Shop page for automatic price submission. This option is only visible when the "Turbo Mode" is disabled.

* **Minimum Cooldown After Pricing Item:** Minimum wait time in milliseconds after pricing an item in the Shop.

* **Maximum Cooldown After Pricing Item:** Maximum wait time in milliseconds after pricing an item in the Shop.

* **Minimum Price Input Box Search Time:** Minimum wait time in milliseconds for the AutoPricer to find the price input box in the page. This option is only visible when the "Turbo Mode" is disabled.

* **Maximum Price Input Box Search Time:** Maximum wait time in milliseconds for the AutoPricer to find the price input box per item to price. This option is only visible when the "Turbo Mode" is disabled.

* **Minimum Auto-Click Update Button Cooldown:** Minimum wait time in milliseconds after pricing all the items and then clicking the "Update" button.

* **Maximum Auto-Click Update Button Cooldown:** Maximum wait time in milliseconds after pricing all the items and then clicking the "Update" button.

## Security Settings

<p align="center">
  <img src="https://raw.githubusercontent.com/Unovamata/Neopets-Shop-And-Attic-Autobuyer-Cracked/main/Autobuyer/Wiki/AutoPricer/06-AutoPricer.png"/>
</p>

* **Attempt to Refresh Through Page Load Failures:** If Neopets' servers reject a request and the page fails to load, this feature will automatically refresh the page after a few seconds.

* **Minimum Typing Speed Cooldown:** Minimum wait time in milliseconds per character typed. This setting mimicks human-like typing.

* **Maximum Typing Speed Cooldown:** Maximum wait time in milliseconds per character typed. This setting mimicks human-like typing.

* **Auto-Enter Neopets PIN:** If enabled, the bot will automatically enter your PIN when updating prices in all the pages of your shop.
    * The entered information will never be stored elsewhere.
    * The extension will never steal your credentials, you can be assured of that.

* **Neopets Security PIN:** Your Neopets PIN. This option is only visible when the "Auto-Enter Neopets PIN" option is enabled.

* **Minimum Cooldown After Typing the PIN Before Clicking the "Update" button:** This option simulates the total time taken for human-like pricing, this cooldown allows for the extension to wait a set amount of time before updating the user's prices to simulate the action of manual shop pricing.

* **Maximum Cooldown After Typing the PIN Before Clicking the "Update" button:** This option simulates the total time taken for human-like pricing, this cooldown allows for the extension to wait a set amount of time before updating the user's prices to simulate the action of manual shop pricing.

## AutoPricer's Analytics

* **User's Shop Monthly Profits:** A monthly timeline of the user's "Sales History" data to compare profit margins throughout time.

* **Most Profitable Items Sold:** A ranking of the most profitable items sold in the user's shop.

* **Most Commonly Sold Items:** A ranking of the most commonly stocked and sold items in the user's shop.

* **Top Recurring Buyers:** A ranking of the most recurring buyers to the user's shop.
