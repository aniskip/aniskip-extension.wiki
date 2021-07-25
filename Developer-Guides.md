## Adding Page Support
In order to add page support, you will need to create a new [`Page`](https://github.com/lexesjan/typescript-aniskip-extension/blob/3dc464c537859f4771a4c365d3d45f52407fe038/src/pages/base_page.types.ts#L1) class in the [`pages`](https://github.com/lexesjan/typescript-aniskip-extension/tree/main/src/pages) folder. This [`Page`](https://github.com/lexesjan/typescript-aniskip-extension/blob/3dc464c537859f4771a4c365d3d45f52407fe038/src/pages/base_page.types.ts#L1) class is mainly used to detect the anime and the episode. You can use the other implemented pages for completed examples.

Adding page support consists of:
   1. Creating a new folder with the name of the page you want to support in the [`pages`](https://github.com/lexesjan/typescript-aniskip-extension/tree/main/src/pages) folder
   1. Creating an `index.ts` file containing an implementation of the [`Page`](https://github.com/lexesjan/typescript-aniskip-extension/blob/3dc464c537859f4771a4c365d3d45f52407fe038/src/pages/base_page.types.ts#L1) class
   1. Creating a `metadata.json` file and adding the page URLs
   1. Registering the new page in the [`PageFactory`](https://github.com/lexesjan/typescript-aniskip-extension/blob/main/src/pages/page_factory.ts) class

### Creating the Page class
The [`Page`](https://github.com/lexesjan/typescript-aniskip-extension/blob/3dc464c537859f4771a4c365d3d45f52407fe038/src/pages/base_page.types.ts#L1) interface outlines all the methods which are used when detecting the anime and episode number used to retrieve the skip times. The [`BasePage`](https://github.com/lexesjan/typescript-aniskip-extension/blob/main/src/pages/base_page.ts) class implements the [`applyRules()`](https://github.com/lexesjan/typescript-aniskip-extension/blob/d9e1760101843d641787aef37f75887ff73498b3/src/pages/base_page.ts#L37) and [`getMalId()`](https://github.com/lexesjan/typescript-aniskip-extension/blob/d9e1760101843d641787aef37f75887ff73498b3/src/pages/base_page.ts#L75) functions. You must extend the [`BasePage`](https://github.com/lexesjan/typescript-aniskip-extension/blob/main/src/pages/base_page.ts) class and implement the `getTitle()`, `getIdentifier()` and `getRawEpisodeNumber()` functions.

The general layout of a page class will look like the following:
```typescript
import BasePage from '../base_page';

class PageName extends BasePage {
  constructor(hostname: string, pathname: string, document: Document) {
    super(hostname, pathname, document);
  }

  getTitle() {
    ...
  }

  getIdentifier() {
    ...
  }

  getRawEpisodeNumber() {
    ...
  }
}

export default PageName;
```

The `getTitle()` is used as a backup to MALSync's API. If the anime information cannot be found using the MALSync API, this title will be used to search the AniList database for possible matches. This title should be the title with spaces and can be in English or Romanised Japanese. In general this can be found somewhere on the page and you would use document query selectors to retrieve the title. Ensure that this title does not include the episode number in it e.g. `... Episode 10`.

The `getIdentifier()` is used to query the MALSync API. It has to be in the form which MALSync uses. If you are unsure what the identifier looks like for the page you want to support, you can take a look at the [database](https://github.com/MALSync/MAL-Sync-Backup/tree/master/data/myanimelist/anime) backup. In general, the identifier can be found in the URL of the website e.g. [AniMixPlay](https://github.com/lexesjan/typescript-aniskip-extension/blob/d9e1760101843d641787aef37f75887ff73498b3/src/pages/animixplay/index.ts#L12). However, this is not always the case e.g. [Crunchyroll](https://github.com/lexesjan/typescript-aniskip-extension/blob/d9e1760101843d641787aef37f75887ff73498b3/src/pages/crunchyroll/index.ts#L4) where the identifier comes from the title and it is URL encoded twice.

The `getRawEpisodeNumber()` is used to retrieve the skip time for a specific episode. This is also generally found in the URL e.g. [AniMixPlay](https://github.com/lexesjan/typescript-aniskip-extension/blob/d9e1760101843d641787aef37f75887ff73498b3/src/pages/animixplay/index.ts#L16). This is the most common and easiest case, but they can also be found on the page and can be retrieved using document query selectors. We should always prefer getting the episode number in the URL as it is the most stable. If it is not available, you can other methods of getting the episode number.

### Adding the Page URLs
You should create a `metadata.json` in the same folder you created the [`Page`](https://github.com/lexesjan/typescript-aniskip-extension/blob/3dc464c537859f4771a4c365d3d45f52407fe038/src/pages/base_page.types.ts#L1) class. This `json` file should adhere to the following interface.

```typescript
interface Metadata {
  page_urls: string[];
}
```

The `page_urls` property contains all of the possible domains that the website uses. For example if the website's domain is `https://example.com` and the streams appear in the `/watch` endpoint, then you would add the `*://example.com/watch/*` in this property. The page URLs should adhere to the [match patterns](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Match_patterns) specification.

The completed example `metadata.json` would look like the following:
```json
{
  "page_urls": ["*://example.com/watch/*"]
}
```

If the page domain changes, simply add more domains in the `page_urls` array.

### Registering the New Page
This is the final step in adding a new page. In the [PageFactory](https://github.com/lexesjan/typescript-aniskip-extension/blob/main/src/pages/page_factory.ts) class, you should add a new case in the switch statement and instantiate your new page class. Try to keep the imports and the switch statement alphabetical.

For example, adding `Example` page with `https://www.example.com` as the domain would look like the following:
```typescript
import { getDomainName } from '../utils/string_utils';
...
import Example from './Example';
...

class PageFactory {
  /**
   * Obtains the page object from the domain
   * @param pathname Provider's url path
   * @param hostname Provider's host
   */
  static getPage(pathname: string, hostname: string) {
    const domainName = getDomainName(hostname);

    switch (domainName) {
      ...
      case 'example':
        return new Example(hostname, pathname, document);
      ...
      default:
        throw new Error(`Page ${hostname} not supported`);
    }
  }
}

export default PageFactory;
```

### Provider Name
When calling the MALSync API, the provider name i.e. the name of the the website you're watching on, is used to find the MAL ID. Generally the provider name is the domain name with the first letter capitalised. If this is not the case, you can override this behaviour by setting the provider name class member in the constructor. For example, [Animepahe](https://github.com/lexesjan/typescript-aniskip-extension/blob/d9e1760101843d641787aef37f75887ff73498b3/src/pages/animepahe/index.ts#L8).

### Troubleshooting
After completing the previous steps, the Aniskip player buttons and skip time indicators should be injected on to the page. If not, take a look at the following troubleshooting steps.

#### Error: Page {pageName} not supported
This error is found in the console. This happens if the `page_urls` has been successfully added but the [`PageFactory`](https://github.com/lexesjan/typescript-aniskip-extension/blob/main/src/pages/page_factory.ts) class is not correctly instantiating the newly created page class. Double check that the switch statement has a case for the new page class.

#### Player Injection is Not Working
If the player buttons are not being injected, this may indicate that players found on the page are not supported. You can check if the [background page](https://github.com/lexesjan/typescript-aniskip-extension/blob/3dc464c537859f4771a4c365d3d45f52407fe038/src/scripts/background/script.ts#L1) is making network requests to the MALSync or Aniskip API. You can do this by opening the Chrome / Firefox DevTools in the `background page` and opening the `Network` tab. If network calls are being made, this means that player domain is present in the `metadata.json` of the supported player but either the styles or the document query selectors used are incorrect.

If the player styles look incorrect, you can add player specific styles in the [`player.scss`](https://github.com/lexesjan/typescript-aniskip-extension/blob/main/src/player_script.scss) file. If you need finer grained detail, you can use domain name specific styles. The styles for the button that open the vote / submit menu are found [here](https://github.com/lexesjan/typescript-aniskip-extension/blob/d9e1760101843d641787aef37f75887ff73498b3/src/player_script.scss#L27). For the styles for button containers itself, you can find the styles [here](https://github.com/lexesjan/typescript-aniskip-extension/blob/d9e1760101843d641787aef37f75887ff73498b3/src/player_script.scss#L151).

If the document query selectors used are incorrect e.g. you cannot see the button but network calls are being made. You can edit the `metadata.json` for the player in question. The players supported can be found [here](https://github.com/lexesjan/typescript-aniskip-extension/tree/main/src/players).

If no network calls are being made, you will need to add the player domain URL in the `metadata.json` for the player in question. You will also need to update the [`PlayerFactory`](https://github.com/lexesjan/typescript-aniskip-extension/blob/main/src/players/player_factory.ts) in a similar fashion to adding a new page into the [`PageFactory`](https://github.com/lexesjan/typescript-aniskip-extension/blob/main/src/pages/page_factory.ts) class.