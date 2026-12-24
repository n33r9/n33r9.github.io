# n33r9.github.io

Academic homepage of **Thao Phuong Khong**: https://n33r9.github.io

Built with the [Academic Pages](https://github.com/academicpages/academicpages.github.io) template (MIT License).

## Editing the site

| To change | Edit |
|-----------|------|
| Home page (About me, Research interests, News, Education) | [`_pages/about.md`](_pages/about.md) |
| Sidebar (name, bio, email, social links) | [`_config.yml`](_config.yml), under `author:` |
| Profile photo | Replace [`images/profile.png`](images), keeping the same file name |
| CV | [`_pages/cv.md`](_pages/cv.md) |
| Publications | [`_publications/`](_publications), one file per paper |
| Research projects (Research menu) | [`_portfolio/`](_portfolio) |
| Teaching | [`_teaching/`](_teaching) |
| Menu | [`_data/navigation.yml`](_data/navigation.yml) |

Put PDF files (CV, papers) in the `files/` folder and link to them as `/files/file-name.pdf`.

## Writing a blog post in the browser

A detailed guide is available in Vietnamese: [`HUONG-DAN-VIET-BLOG.md`](HUONG-DAN-VIET-BLOG.md).

1. Open the [`_posts`](_posts) folder and choose **Add file → Create new file**.
2. Name the file `YYYY-MM-DD-post-name.md`, for example `2026-12-21-heap-exploit.md`.
   The post will be published at `https://n33r9.github.io/posts/post-name.html`.
3. Copy the template from [`_drafts/blog-post-template.md`](_drafts/blog-post-template.md), edit the settings at the top, and write the content in Markdown:

   ```markdown
   ---
   title: "Post title"
   category: pwn
   ---

   Post content.
   ```

4. Click **Commit changes**. The post goes live in about 2 to 3 minutes. You can follow the build in the **Actions** tab.

To add images, open the [`images`](images) folder, choose **Add file → Upload files**, and commit. Then use `![description](/images/file-name.png)` in the post.

## If the build fails

If the site does not update, open the **Actions** tab and look at the failed run. The usual cause is a syntax error in the settings between the `---` lines at the top of a post, such as a title that contains `:` but is not in quotes.
