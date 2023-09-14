# Fomo Player User Manual

## Table of Contents
- [Introduction](#introduction)
- [Getting Started](#getting-started)
- [Main Features](#main-features)
  - [Track Preview and History](#track-preview-and-history)
  - [Supported Music Sources](#supported-music-sources)
  - [Track Matching](#track-matching)
  - [Relevance Sorting](#relevance-sorting)
  - [Ignoring Artists and Labels](#ignoring-artists-and-labels)
  - [Email Notifications](#email-notifications)
  - [Search Notifications](#search-notifications)
  - [Following Artists, Labels, and Playlists](#following-artists-labels-and-playlists)
  - [Social and Sharing Features](#social-and-sharing-features)
  - [Keyboard and Media Controls](#keyboard-and-media-controls)
  - [Extending Fomo Player](#extending-fomo-player)
  - [Google Chrome Extension](#google-chrome-extension)
  - [Open Source, Contributions, and Feedback](#open-source-contributions-and-feedback)
  - [Reporting Issues and Additional Links](#reporting-issues-and-additional-links)

## Introduction
Fomo Player is an open-source music discovery service designed primarily for DJs. Its main purpose is to help users find newly released music that matches their preferences. Fomo Player offers a secure login process via Google accounts and respects user privacy by minimizing the data fetched from Google.

## Getting Started
To get started with Fomo Player, follow these steps:

1. **Login with Google Account**
   - Click the "Continue with Google" button on the Fomo Player website ([fomoplayer.com](https://fomoplayer.com)).
   - This secure login method eliminates the need to create a new account.
   - Fomo Player only stores a Google account number and does not store users' email addresses for enhanced privacy.

2. **Set Up Your Preferences**
   - After logging in, access the settings by clicking the "burger" icon (three horizontal lines) in the top left corner of the UI.
   - From the menu that opens, select "Settings."
   - In settings, navigate to the "Follow" tab to customize your music recommendations.

## Main Features

### 1. Track Preview and History
Fomo Player offers the convenience of listening to short track previews and maintains a history of your listened tracks. Additionally, the service provides multiple previews for tracks, including some that may contain the entire track. This gives you a better understanding of the music you're interested in.

### 2. Supported Music Sources
Fomo Player supports music from the following sources:
- Bandcamp
- Beatport
- Spotify

You can easily access tracks from these sources within Fomo Player.

### 3. Track Matching
Fomo Player intelligently matches tracks from different sources, reducing the number of tracks you need to sift through.

### 4. Relevance Sorting
Fomo Player enhances your music discovery experience with relevance sorting. You can customize these preferences in the settings:

- **Custom Sort Order:** Tailor the order in which tracks are displayed based on your preferences.
- **Starring Artists:** Elevate your favorite artists' new releases to the top of your list.
- **Starring Labels:** Highlight your preferred labels to receive recommendations based on your label preferences.
- **Marking Tracks as Purchased:** Prioritize artists, labels, and tracks whose music you've purchased.

### 5. Ignoring Artists and Labels
Fomo Player understands the need to avoid irrelevant tracks. You can ignore all releases by an artist on a label to enhance your music discovery:

- While browsing tracks, you can ignore artists and labels by clicking the "Ignore" button in the tracklist.
- Alternatively, access the settings by clicking the "burger" icon (three horizontal lines) in the top left corner of the UI.
- From the menu that opens, select "Settings."
- In settings, go to the "Ignores" tab to manage your ignored artists and labels.

### 6. Email Notifications
Fomo Player offers email notifications for new tracks based on saved searches. Here's how to set up email notifications:

- Access the settings by clicking the "burger" icon (three horizontal lines) in the top left corner of the UI.
- From the menu that opens, select "Settings."
- In settings, set up and save searches based on your music preferences.
- Fomo Player will send email notifications when there are new results for your stored searches.

### 7. Search Notifications
Fomo Player allows you to subscribe to search notifications for specific searches. Here's how to do it:

- Navigate to the search UI.
- Next to the search field, click the "Subscribe" button to receive notifications for that search.

You can manage your search notifications in the "Notifications" tab in settings:

- Access the settings by clicking the "burger" icon (three horizontal lines) in the top left corner of the UI.
- From the menu that opens, select "Settings."
- In settings, go to the "Notifications" tab to manage your search notifications.

## Following Artists, Labels, and Playlists

To follow artists, labels, and playlists, follow these steps:

1. **Initial Following Setup**
   - Go to the "Follow" tab in the settings.
   - Use the search feature to find and select your favorite artists, labels, or playlists.
   - You can search by name or paste URLs from supported music services into the search field.

2. **Follow Button in Track List**
   - While browsing tracks, you can follow artists, labels, and playlists by clicking the "Follow" button in the track list.

## Social and Sharing Features

### 1. Cart Management
Fomo Player's cart feature allows you to create an unlimited number of carts to store tracks for different purposes. The same track can be added to multiple carts. You can manage cart sharing settings in the settings menu:

- Browse and preview tracks.
- Click the "Add to Cart" button for tracks you want to save.
- Create multiple carts for various purposes.
- Share the contents of your carts with friends or collaborators using unique URLs.

### 2. Spotify Integration
Fomo Player seamlessly integrates with Spotify to provide additional functionality. You can manage cart synchronization with Spotify playlists in the settings:

- Synchronize your Fomo Player cart with Spotify playlists.
- Listen to complete tracks on Spotify for a more in-depth preview.
- Easily share your cart contents with other Spotify users.

### 3. Multiple Previews and Search Links
As Fomo Player combines information from various music services, it can provide multiple different previews for tracks, including some that may contain the entire track. Additionally, if the listed tracks are not (yet) found on some services, Fomo Player provides search links to help you locate them. For sharing purposes and listening to complete tracks, a YouTube search link is also provided.

## Keyboard and Media Controls

Fomo Player is designed to make it easier and more efficient to go through tracks. You can use keyboard shortcuts and media controls to control the player. Keyboard shortcuts provide quick actions, while media controls allow you to control playback using external media buttons. The behavior of fast forward/next and rewind/previous buttons differs slightly from traditional music players. They seek forward/backward, but you can jump to the next/previous track by double-clicking these buttons.

## Extending Fomo Player

One of the strengths of Fomo Player is its extensibility. It should be relatively simple to add new music services to the service. This requires the addition of logic that fetches the required information from the music service and transforms that into the form accepted by Fomo Player. While there's no documentation for this form yet, you can look at the current information and transformations for examples.

Additionally, it might be possible to utilize generative AI, such as ChatGPT or other similar tools, for generating the logic required to extract information from new services.

The transformations from store JSON to the JSON accepted by Fomo Player are currently done using the "partial.lenses" library. This library allows you to implement transformations in a relatively terse and declarative manner, making it easier to understand the transformation process. While the learning curve of this library might be slightly steep, it is worth it as the library can be a very powerful tool in transforming JavaScript objects.

## Google Chrome Extension

The Fomo Player codebase also contains a Google Chrome extension that enhances your music discovery experience. With this extension, you can send information about previously purchased tracks as well as tracks from any page on Beatport to Fomo Player. The extension also supports sending tracks from Bandcamp pages to Fomo Player, making it easier than ever to build your music library.

## Open Source, Contributions, and Feedback

Contributions to the service are very welcome, be it code, UI/UX design, feature requests, or any kind of feedback. Fomo Player is an open-source application, and it's free for use and modifications for personal use. You can find the source code on our GitHub repository ([GitHub.com/gadgetmies/fomoplayer](https://github.com/gadgetmies/fomoplayer)). Feel free to contribute or customize it to suit your needs.

Your feedback and contributions help us improve Fomo Player, making it a better tool for music discovery and enjoyment. We appreciate your support and look forward to making Fomo Player even more powerful and user-friendly with your help.

## Reporting Issues and Additional Links

Access additional links in the menu by clicking the "burger" icon (three horizontal lines) in the top left corner of the UI. The menu includes links to:

- **Settings:** Customize your Fomo Player experience.
- **GitHub Repository:** Access the source code and contribute to the project.
- **GitHub Issues:** Report any issues or bugs you encounter while using the service. Your feedback helps us improve Fomo Player, and we appreciate your contributions.
