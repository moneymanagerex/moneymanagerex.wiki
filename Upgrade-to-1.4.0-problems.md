# Solutions for problems user may encounter during the upgrade to MMEX v1.4.0

## Table of contents
* [UNIQUE constraint failed: CURRENCYFORMATS_V1_NEW.CURRENCY_SYMBOL](#unique-constraint-failed-currencyformats_v1_newcurrency_symbol)

## UNIQUE constraint failed: CURRENCYFORMATS_V1_NEW.CURRENCY_SYMBOL

### Symptom
Upgrade fails with following message:

![screenshot 2018-04-26 11 34 21](https://user-images.githubusercontent.com/6927151/39281133-8aeef274-4946-11e8-9ca9-306cd6e56fb2.png)

### Solution
1. Open your database with old MMEX version (i.e. v1.3.3)
2. Download [empty_symbol_in_used_curr.mmdbg](https://raw.githubusercontent.com/moneymanagerex/database/master/empty_symbol_in_used_curr.mmdbg)
3. Run empty_symbol_in_used_curr.mmdbg script using `Tools`->`Database`->`Database Debug` menu command
4. If there are any currencies listed at the end of debug window:

   ![mmex1](https://user-images.githubusercontent.com/3155552/39420190-c4d1e1d4-4c63-11e8-8d5e-c5b63ca1d4fa.png)

   1. Open `Tools`->`Organize Currency...` dialog
   2. Find listed currency in left panel and select list entry
   3. Double clik (or press `Edit` button)
   4. Enter right currency symbol (like USD, EUR etc.) into `Currency Symbol` then press `OK` button. You can find right currency symbol at [ISO 4217 Maintenance Agency](https://www.currency-iso.org/) website in xls or XML lists [here](https://www.currency-iso.org/en/home/tables/table-a1.html) or [here](https://www.currency-iso.org/en/home/tables/table-a3.html).
   6. Repeat from step 3 above to verify all currencies are fixed

5. Download [duplicated_symbol_in_used_curr.mmdbg](https://raw.githubusercontent.com/moneymanagerex/database/master/duplicated_symbol_in_used_curr.mmdbg)
6. Run duplicated_symbol_in_used_curr.mmdbg script using `Tools`->`Database`->`Database Debug` menu command
7. If there are any accounts listed at the end of debug window:

   ![mmex2](https://user-images.githubusercontent.com/3155552/39420196-c87a4f56-4c63-11e8-9cb3-d7f004aa2e57.png)

   1. Open `Accounts`->`Edit Account` menu command, select account listed in debug window and press `OK`
   2. Press `Currency` button to change currency
   3. You must select only one currency for your all accounts using the same currency symbol like USD or EUR. You cannot use i.ex. *EURO*, *My euro* and *EURO-ITALY* in your accounts configuration if they use same EUR symbol. You should use only one of them and leave the rest unused.
   4. Press `Select` button after selecting right list item in the left panel
   5. Press `OK` button to close Edit Account dialog
   6. Repeat from step 6 above to verify all currencies are fixed

8. Download [remove_all_unused_curr_history.mmdbg](https://raw.githubusercontent.com/moneymanagerex/database/master/remove_all_unused_curr_history.mmdbg)
9. Run remove_all_unused_curr_history.mmdbg script using `Tools`->`Database`->`Database Debug` menu command. It's OK if this fails with `no such table: CURRENCYHISTORY_V1` error
10. Download [remove_all_unused_curr.mmdbg](https://raw.githubusercontent.com/moneymanagerex/database/master/remove_all_unused_curr.mmdbg)
11. Run remove_all_unused_curr.mmdbg script using `Tools`->`Database`->`Database Debug` menu command
12. Exit from MMEX
13. Open your database with MMEX v1.4.0 - your database should be upgraded to new version without errors now
14. Download [currencies_update_patch.mmdbg](https://raw.githubusercontent.com/moneymanagerex/database/master/currencies_update_patch.mmdbg)
15. Run currencies_update_patch.mmdbg script using `Tools`->`Database`->`Database Debug` menu command
