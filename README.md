# The Professional Shopper Blog

This repository contains the static HTML and CSS files for "The Professional Shopper," a professional, magazine-style companion blog for the main `cataloguethisweek.com` website. The site is designed to provide authoritative analysis and strategic insights for serious shoppers, built entirely without JavaScript.

## Project Overview

The blog's purpose is to serve as an analytical resource for consumers who want to optimize their grocery spending. It moves beyond simple deal-spotting to provide in-depth strategies for leveraging loyalty programs, understanding sales cycles, and making data-driven purchasing decisions. It supports the main `cataloguethisweek.com` platform by providing expert commentary and driving traffic from users seeking to master the art of strategic shopping.

### Design & Tone Choices

Based on the project's random selection requirements, the following identity was established for this version of the blog:

*   **Language:** English (US)
*   **Theme:** Magazine / Editorial (Utilizing a structured, grid-based layout, strong typography, and a professional color palette of dark gray, white, and a deep blue accent).
*   **Font:** Roboto Slab (A strong serif font from Google Fonts, chosen for its authoritative and highly readable headlines).
*   **Tone of Voice:** Professional & Authoritative

This results in a blog with a clean, expert feel that positions the content as credible, analytical, and indispensable for any serious shopper.

### Technical Specifications

*   **Frameworks:** None. This is a pure HTML5 and CSS3 static website.
*   **Styling:** A single `styles.css` file manages all styling, including the editorial theme, responsive layouts, and typography.
*   **Responsiveness:** The layout is mobile-first, using CSS Flexbox and Grid to adapt to all screen sizes.
*   **Dependencies:** The only external resource is the "Roboto Slab" font fetched from Google Fonts.

## File Structure

The project uses a simple, flat structure for easy management.

```
/
├── index.html                  # Homepage - Features the latest analyses
├── offers.html                 # A directory of key international flyers
├── about.html                  # About Us page explaining our analytical mission
├── contact.html                # Contact page
├── styles.css                  # All CSS styles for the website
├── article-coles-au.html       # Analysis of Coles & Flybuys (AU)
├── article-no-frills-ca.html   # Analysis of No Frills & PC Optimum (CA)
├── article-rewe-de.html        # Analysis of REWE & Payback (DE)
├── article-lidl-uk.html        # Analysis of Lidl & Lidl Plus (UK)
├── article-costco-us.html      # Analysis of Costco & Bulk Buying (US)
├── article-checkers-za.html    # Analysis of Checkers & Xtra Savings (ZA)
└── README.md                   # This documentation file
```

### How to Add a New Article

Adding new analysis is straightforward. Follow these steps:

1.  **Create a New File:** Create a new HTML file in the root directory (e.g., `article-new-analysis.html`).
2.  **Use a Template:** Copy the entire content from an existing article file (like `article-costco-us.html`) and paste it into your new file. This ensures the structure and styling are consistent.
3.  **Update Head Content:** In the `<head>` section of the new file, update the `<title>` and `<meta>` description/keywords tags to reflect the new article's topic.
4.  **Update Article Header:** Change the `<h1>` to the new article's title. Update the publish date and category.
5.  **Write New Content:** Replace the sample text within the `<div class="article-content">` with your new 600-word analysis, maintaining the professional and authoritative tone.
6.  **Update Sidebars:** Update the "Related Analyses" list in your new article's sidebar. It is also best practice to add a link to your new article in the sidebars of the *other* existing articles to improve internal linking.
7.  **Add to Homepage:** Open `index.html` and add a new `<article class="article-card">` block in the "Latest Analyses" section. Update the link, title, and excerpt to point to your new article file.
