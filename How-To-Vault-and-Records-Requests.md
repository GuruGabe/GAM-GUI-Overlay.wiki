Google Vault keeps, searches and exports data for investigations and public records requests. You need
Vault licenses and the Vault privileges.

## Answer a public information request

The *Public Information Requests* section takes a request from start to finish.

![Starting a public information request](images/pir_start.png)

### 1. Start

1. Open [Start a request](Tasks-Public-Information-Requests#start-a-request---search-and-export-workflow).
2. Give the request a number or name.
3. Choose the services to search: Gmail, Drive, Chat, Calendar, Groups and Gemini.
4. Choose whose data: certain people, a CSV column, a group, an OU or everyone.
5. Enter the search words and the dates. Write `AND`, `OR` and `NOT` in capitals; in small letters
   Vault treats them as ordinary words.
6. Choose *Yes* for a **hold** if nothing may be deleted while the request is open.
7. Click **Run**. GAMGUI shows how many items match before it makes the exports. If the number looks
   wrong, stop and change the search.

It can wait and download the exports, or you can leave and come back.

### 2. Check and download

[Check a request and download its exports](Tasks-Public-Information-Requests#check-a-request-and-download-its-exports-workflow) shows each export's status and
downloads what is ready. *Package the request* makes one `.zip` to hand over, with a list of the files
and their checksums.

Vault deletes an export 15 days after it was made, so download it before then.

### 3. Close

After the request is answered, [Close a request](Tasks-Public-Information-Requests#close-a-request---remove-its-holds-close-the-matter-destructive) removes the holds and
closes the matter. Type `CLOSE` to confirm. Your downloaded files stay.

> [!IMPORTANT]
> Review and redact the files before you release them. GAMGUI finds and downloads data; it cannot
> decide what the law lets you give out.

## Other matters

[Create a matter - searches, holds and exports](Tasks-Vault#create-a-matter---searches-holds-and-exports-workflow) does the same for an investigation or a legal
case, with matching tasks to check and close it.

The other Vault tasks do one step each: [Create hold](Tasks-Vault#create-hold), [Create a saved search query](Tasks-Vault#create-a-saved-search-query),
[Create export](Tasks-Vault#create-export) and [Download export](Tasks-Vault#download-export).

## If a hold keeps an account from being deleted

[List holds](Tasks-Vault#list-holds) shows the holds in every matter.
[Update hold](Tasks-Vault#update-hold-addremove-accounts) takes one account out of a hold. Ask whoever is responsible for the case first.
