# Badge-Making Instructions

## Prepare the Badge Design

Badges are printed on Avery 5392 name badge insert refills.

1. Go to the Avery website, search for [5392 template Word](https://www.avery.com/templates/5392), and download the Microsoft Word template.
2. Open the badge template design and remove the pronoun placeholders and the name placeholder.
3. Download the design as a PNG with 1200x900 dimensions.

## Prepare the Attendee List

1. In Luma, download the attendees as a CSV file.
2. Clean the data (typos, capitalization, extra spaces, duplicate attendees, etc.) before you proceed.

Because the badges are double-sided, the CSV needs two extra columns so the back of each badge matches the person on the front.

1. Add two columns next to the first name and last name columns and title them as: `First_back` and `Last_back`.
2. Write a formula that swaps every two people in the spreadsheet (this is to prevent names being switched around, because the back of the badges are printed on the same paper). For example, if the first attendee's first and last names are in C3 and D3 respectively, and the second attendee's first and last names are in C4 and D4 respectively, the appropriate formula for the first two cells of `First_back` would be `=C4` and `=C3`, and the formulas for the first two cells of `Last_back` would be `=D4` and `=D3`. Drag the formulas down the whole column and set the cell format to General when you're done.
3. Download the file twice, one for the front and one for the back.

## Editing Badges in Word

1. Open the Microsoft Word template.
2. Go to the **Mailings** tab and select **Start Mail Merge** -> **Labels**.
3. Choose **Avery US Letter** for the label vendor, and under product number, select **5392 Name Badges Insert Refills**.
4. Click the **+** at the top left of the table, then apply **All Borders**.
5. Insert the badge PNG into the first label. Right-click the image and select **Wrap Text** -> **In Front of Text**, then resize it to fit the border. Once it fits, right-click the image again and select **Send to Back** -> **Behind Text** to type over it.
6. In the **Mailings** tab, select **Select Recipients** -> **Use an Existing List**, then choose the registration CSV. Confirm the encoding (Unicode) and "Next Record" will appear on all of the badges on the template.
7. Use **Insert Merge Field** and choose **First Name**. Press `Shift + Enter` for a line break, then insert **Last Name**. Match the merge fields to the column names in your CSV.
8. Format the text as follows:
   - Font: Inter
   - First name: 32 pt, bold
   - Last name: 21 pt
   - Color: Berkeley Primary Blue, hex `002676` (use the eyedropper to match it)
   - Alignment: centered, with 1.0 line spacing
9. Go to **Mailings** -> **Update Labels** to copy the layout to every label on the page.
10. Before finishing the merge, select **No Border**, then click **Update Labels** again.
11. Click **Finish & Merge** -> **Edit Individual Documents**.
12. Save the result as a PDF, and then print on the label paper.

Repeat the process with the file downloaded for the back of the badges (and remember to flip it over). **Do not duplicate the first Word document:** the back document uses the `First_back` and `Last_back` merge fields, which need to be built separately to work properly in Word.
