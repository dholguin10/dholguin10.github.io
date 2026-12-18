# How I created my E-Portfolio 

## Introduction                                                                                                   · [Back to home](../)
In this section I am going to guide you through how I made my e-portfolio step by step to highlight my understanding and knowledge.   
## Creating the Repository
I started by creating a GitHub account, and in class we went step by step through how to create a repository. I created a repository to house all of the work we have done in class and to showcase my knowledge and understanding of the concepts we have learned.

1. Sign in to [GitHub](https://github.com) and click the **+** at the top right, then **New repository**.
2. Name the repository exactly `<your_github_username>.github.io`. For me, that is `dholguin10.github.io`. This special name tells GitHub to publish the repository as a personal website.
3. Set the repository to **Public** and click **Create repository**.

## Setting up GitHub Pages
After creating my repository, I added a theme and configured GitHub Pages so the repository would be displayed as a website. These are the exact steps I took:

1. **Download the theme.** Go to the [Minimal theme repository](https://github.com/pages-themes/minimal), click the green **Code** button, and choose **Download ZIP**. Unzip the folder on your computer.
2. **Copy the theme into your repository.** In your `<username>.github.io` repository, click **Add file → Upload files**. Drag in all of the unzipped theme files (such as `_config.yml`, `index.md`, `Gemfile`, and the `.scss` style files) and click **Commit changes**.
3. **Edit the `_config.yml` file.** Open `_config.yml`, click the pencil icon, and replace its contents with your own information. Mine looks like this:

   ```yaml
   remote_theme: pages-themes/minimal@v0.2.0
   title: Diego Holguin
   logo: img.png
   description: Supply Chain Analytics Grad Student at CSUSM
   show_downloads: False
   theme: jekyll-theme-minimal
   ```

   - `title` is the name shown at the top of the site.
   - `description` is the short line under your name.
   - `logo` is the picture shown on the left (I uploaded my headshot as `img.png` to the main folder).
   - `remote_theme` and `theme` tell GitHub to use the Minimal theme.

   Click **Commit changes** to save.
4. **Turn on GitHub Pages.** Go to **Settings → Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose the **main** branch and the **/ (root)** folder, and click **Save**.
5. **Wait for the site to build.** Click the **Actions** tab to watch the build. When it shows a green check mark (usually within 1 to 2 minutes), the site is live.
6. **Visit the website.** Open `https://<username>.github.io` (mine is [dholguin10.github.io](https://dholguin10.github.io)). From now on, every change committed to the repository shows up on the live website after it rebuilds.

## Editing The Homepage
When editing I decided to use my resume as a good starting base for what to include onto my website. I did this because as I continue to work and gain new skills I am able to update it as I go along with making it relevant to what I am applying for. I also added a picture of me that is professional looking as a way for someone to see me. 

## Customizing the Website 
When customizing the website I added specific subsections and bolded them to highlight a change or a new part of the website. I also bulleted different skills or experiences to not only showcase that I understand how to navigate GitHub markdown, but also make it easier to navigate through the website

## Resources Used 
- Jekyll Documentation
- GitHub Pages Documentation
- OM 620 & OM 621 course material

## Screenshots

### Repository Setup
![Repository Setup](repository.png)
This screenshot shows my GitHub repository and portfolio files.

### Homepage Development
![Homepage Development](index.png)
This screenshot shows the development of my portfolio homepage.

### Professional Headshot
![Professional Headshot](headshot.png)
This image was added to personalize my e-portfolio.

### Final E-Portfolio
![Final E-Portfolio](finalportfolio.png)
This screenshot shows the completed portfolio website.
