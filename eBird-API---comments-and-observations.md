# Codes 

## Region Codes
Codes for countries, subnational1 and subnational2 are based on [ISO 3166](https://en.wikipedia.org/wiki/ISO_3166). Country codes are based on [ISO 3166-1 alpha 2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2). Codes for subational1 regions are based on [ISO 3166-2](https://en.wikipedia.org/wiki/ISO_3166-2).

## Locale Codes
The eBird API provides the common names for a species in various languages. The codes comprise a two letter code from [ISO 639-1](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes). In some instances, notably English, French and Spanish there are variations for each country, e.g. es_EC (Ecuador). The full list of supported locales can be found [here](https://help.ebird.org/customer/portal/articles/1596582-common-name-translations-in-ebird). The language code is always lower case and the country variation is upper case. The python library will correct the case when validating to see if the value matches one of the support locales so you don't need to worry about this.

# Inconsistencies
APIs are remarkably hard to get right. It's a lot of work creating one and inevitably inconsistencies show up when you look at all the end-points together.

* There are three different query parameters for specifying the language in which species names are returned: `locale`, `sppLocale` and `groupNameLocale`. The genus and common names for species are the only things which are localised and in any case you probably would not want to mix locales even if there were other fields which could be. The python code hides this - all API functions use the argument `locale`. 
