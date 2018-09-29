# Solutions for problems user may encounter during the upgrade to MMEX v1.4.0

## Table of contents
* [Windows protected your PC](#windows-protected-your-pc)
* [UNIQUE constraint failed: CURRENCYFORMATS_V1_NEW.CURRENCY_SYMBOL](#unique-constraint-failed-currencyformats_v1_newcurrency_symbol)
* [Translation cannot be loaded](#translation-cannot-be-loaded)

## Windows protected your PC

### Symptom
Windows don't allow to run MMEX executable displaying following pop-up:

![screenshot 22](https://user-images.githubusercontent.com/3155552/39425707-e790c62c-4c7c-11e8-993b-552983f5ef69.png)

### Solution

Read TechRepublic article [Built-in SmartScreen technology provides extra protection in Windows 8](https://www.techrepublic.com/blog/windows-and-office/built-in-smartscreen-technology-provides-extra-protection-in-windows-8/) for details how to configure SmartScreen to allow run non-signed applications in Windows 8 & 10.

## UNIQUE constraint failed: CURRENCYFORMATS_V1_NEW.CURRENCY_SYMBOL

### Symptom
Upgrade fails with following message:

![screenshot 2018-04-26 11 34 21](https://user-images.githubusercontent.com/6927151/39281133-8aeef274-4946-11e8-9ca9-306cd6e56fb2.png)

### Solution
1. Start MMEX version v1.3.3
2. Open your database file. If you tried to open it with v1.4.0 earlier you should use backup copy with `_upgrade_v7_` in the filename.
3. Download [empty_symbol_in_used_curr.mmdbg](https://raw.githubusercontent.com/moneymanagerex/database/master/debug_scripts/empty_symbol_in_used_curr.mmdbg)
4. Run empty_symbol_in_used_curr.mmdbg script using `Tools`&rarr;`Database`&rarr;`Database Debug` menu command
5. If there are any currencies listed at the end of debug window:

   ![mmex1](https://user-images.githubusercontent.com/3155552/39420190-c4d1e1d4-4c63-11e8-8d5e-c5b63ca1d4fa.png)

   1. Open `Tools`&rarr;`Organize Currency...` dialog
   2. Find listed currency in left panel and select list entry
   3. Double clik (or press `Edit` button)
   4. Enter right currency symbol (like USD, EUR etc.) into `Currency Symbol` then press `OK` button. You can find right currency symbol at [ISO 4217 Maintenance Agency](https://www.currency-iso.org/) website in xls or XML lists [here](https://www.currency-iso.org/en/home/tables/table-a1.html) or [here](https://www.currency-iso.org/en/home/tables/table-a3.html).
   6. Repeat from step 4 above to verify all currencies are fixed

6. Download [duplicated_symbol_in_used_curr.mmdbg](https://raw.githubusercontent.com/moneymanagerex/database/master/debug_scripts/duplicated_symbol_in_used_curr.mmdbg)
7. Run duplicated_symbol_in_used_curr.mmdbg script using `Tools`&rarr;`Database`&rarr;`Database Debug` menu command
8. If there are any accounts listed at the end of debug window:

   ![mmex2](https://user-images.githubusercontent.com/3155552/39420196-c87a4f56-4c63-11e8-9cb3-d7f004aa2e57.png)

   1. Open `Accounts`&rarr;`Edit Account` menu command, select account listed in debug window and press `OK`
   2. Press `Currency` button to change currency
   3. You must select only one currency for your all accounts using the same currency symbol like USD or EUR. You cannot use i.ex. *EURO*, *My euro* and *EURO-ITALY* in your accounts configuration if they use same EUR symbol. You should use only one of them and leave the rest unused.
   4. Press `Select` button after selecting right list item in the left panel
   5. Press `OK` button to close Edit Account dialog
   6. Repeat from step 7 above to verify all currencies are fixed

9. Download [remove_all_unused_curr_history.mmdbg](https://raw.githubusercontent.com/moneymanagerex/database/master/debug_scripts/remove_all_unused_curr_history.mmdbg)
10. Run remove_all_unused_curr_history.mmdbg script using `Tools`&rarr;`Database`&rarr;`Database Debug` menu command. It's OK if this fails with `no such table: CURRENCYHISTORY_V1` error
11. Download [remove_all_unused_curr.mmdbg](https://raw.githubusercontent.com/moneymanagerex/database/master/debug_scripts/remove_all_unused_curr.mmdbg)
12. Run remove_all_unused_curr.mmdbg script using `Tools`&rarr;`Database`&rarr;`Database Debug` menu command
13. Exit from MMEX
14. Open your database with MMEX v1.4.0. If you tried to open it with v1.4.0 earlier you should use backup copy with `_upgrade_v7_` in the filename. Your database should be upgraded to new version without errors now.
15. Download [currencies_update_patch.mmdbg](https://raw.githubusercontent.com/moneymanagerex/database/master/debug_scripts/currencies_update_patch.mmdbg)
16. Run currencies_update_patch.mmdbg script using `Tools`&rarr;`Database`&rarr;`Database Debug` menu command

## Translation cannot be loaded

### Symptom
Previously used language cannot be loaded and MMEX is started in different (i.e. English) language.
Language selection option cannot be found in the Options settings.

### Solution

Use `View`&rarr;`Switch Application Language` menu to select the preferred UI language then restart MMEX.
