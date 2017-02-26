# `Lombok`
This repository uses lombok to avoid the Getter/Setter boilerplate code in many classes.
Therefore you need to install Lombok for you IDE:

## IntelliJ - Plugin Installation

- Using IDE built-in plugin system on Windows:
  - <kbd>File</kbd> > <kbd>Settings</kbd> > <kbd>Plugins</kbd> > <kbd>Browse repositories...</kbd> > <kbd>Search for "lombok"</kbd> > <kbd>Install Plugin</kbd>
- Using IDE built-in plugin system on MacOs:
  - <kbd>Preferences</kbd> > <kbd>Settings</kbd> > <kbd>Plugins</kbd> > <kbd>Browse repositories...</kbd> > <kbd>Search for "lombok"</kbd> > <kbd>Install Plugin</kbd>
- Manually:
  - Download the [latest release](https://github.com/mplushnikov/lombok-intellij-plugin/releases/latest) and install it manually using <kbd>Preferences</kbd> > <kbd>Plugins</kbd> > <kbd>Install plugin from disk...</kbd>

Restart IDE.

## Eclipse - Plugin Installation

Download the latest `lombok.jar` from the [official Website](https://projectlombok.org/download.html).

Just run `lombok.jar` which will open the setup dialog, you need to specify your eclipse installation path here.


# `Pull Requests`

Please create your pull requests against the `develop` branch.

# `Javadoc`

This project uses javadoc to create a html documentation of the source code.

When writing javadoc comments please follow this guideline:

 - Punctuate every class and method description (sentence or phrase) with a period.
 - Starting with an action word, describe what each class and method does.
 - Avoid just restating the class or method name (e.g., Avoid updateLocalization(...) → Updates the localization OR @param key the key).
 - Describe the most important details in the first sentence, because it is the only one shown in the class/method summary.
 - Include all relevant tags (@param, @return, etc) for each method; without them, the method Javadoc is incomplete.
 - Start a method description with Returns, if the method returns a value.
 - Don’t explicitly refer to collections in descriptions (e.g., list of articles). Use, instead, the plural (e.g., the articles) or “all the” (e.g., all the articles).
 - When referring to another class, create a link by using {@link entity} (e.g., {@link TwitchClient}) 
 - Begin boolean parameter descriptions with whether.
 - Describe exceptions (e.g., @throws) in past tense.

## Examples

### Class
```java
/**
 * Short Descriptions
 * <p>
 * Detailed Description
 *
 * @author First Person
 * @author Second Person
 * @version %I%, %G%
 * @since 1.0
 */
public class ...
```

### Method
```java
/**
 * Returns a list of users who follow a specified channel, sorted by the date when they started following the channel (newest first, unless specified otherwise).
 * <p>
 * Requires Scope: none
 *
 * @param limit     Maximum number of most-recent objects to return (users who started following the channel most recently). Default: 25. Maximum: none.
 * @param direction Direction of sorting. Valid values: asc (oldest first), desc (newest first). Default: desc.
 * @return Returns all followers.
 */
```