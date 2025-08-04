## 🧹 Data Cleaning
Steps performed in data cleaning:
1. **Type Conversion**  
   - Converted `rating`, `rating_count`, `discounted_price`, `actual_price`, and `discount_percentage` to numeric.
2. **String Cleaning**  
   - Removed `%` from `discount_percentage` and commas from `rating_count`.
3. **Category Splitting**  
   - Separated `category` into `main_category` and subcategories.
4. **Review Explosion**  
   - Split multiple reviews in one row into separate rows for accurate analysis.
5. **Missing Values Handling**  
   - Filled missing numeric values with `0` or used nullable integers (`Int64`).
6. **Duplicates Removal**  
   - Dropped duplicate rows.
