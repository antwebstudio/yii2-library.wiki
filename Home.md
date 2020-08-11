## Database Table

- ks_library_book - data of book, like ISBN
- ks_library_book_author - author of book
- ks_library_book_author_map - author to book mapping
- ks_library_book_borrow - book copied borrowed record
- ks_library_book_copy - book copies, some book (same title and ISBN) may have 2 or more copies in the library, but each of them having different ID / barcode, so this is the table to store each copy.
- ks_library_book_publisher - publisher of book
- ks_library_category_code - different category code for category, currently use dewey and udc code (kind of international code to categorize book)
- ks_library_deposit_money - keep track which user/member paid their deposit money
