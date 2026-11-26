# Week 5 Portfolio
summry of week 5  
..


## Task 1
###　Scoreing Sheet

| Characteristic | Score (1-5) | Evidence |
|---|---|---|
| Functional Suitability | 4 | Search, walking routes and offline maps work well. However, bus times in rural Donegal are sometimes missing or wrong, so I check the operator's timetable as a workaround. |
| Performance Efficiency | **3** | During a 30-minute navigation, the battery drops quickly and the phone gets warm. On a weak mobile signal, the map tiles load slowly. |
| Compatibility | 4 | Addresses in my calendar and links in WhatsApp open directly in the app, and I can share my live location with friends. |
| Usability | **3** | Basic search is easy, but the main screen is crowded with buttons, layers and adverts for places. It took me a long time to find the setting for downloading offline maps. |
| Reliability | 4 | The app rarely crashes. Sometimes it loses my GPS position between tall buildings and gives a wrong turn instruction for a few seconds. |
| Security | 4 | My data is protected by my Google account with two-step verification. However, the app asks for location access "all the time", and the location history settings are hard to find. |
| Maintainability | 4 | I cannot see the code, so this score is based on indirect evidence only: there are frequent updates, and problems that I noticed were fixed within a few weeks. My confidence in this score is low. |
| Portability | 5 | The app works on Android, iOS and in a web browser, and my saved places sync across all of them. |

### The two weakest characteristics

1. **Performance Efficiency (3):** high battery use and slow loading on a weak signal
2. **Usability (3):** a crowded interface, and important settings are hard to find

### Which view of quality my scoring reflects

My score for usability mainly reflects the user view of quality: I judged the app by how well it fits *my* purpose when I use it, for example how quickly I can find a setting. This is different from the product view, which looks inside the product at its internal characteristics (such as the structure of the code), or the manufacturing view, which asks whether the product conforms to its specification. This also explains why my Maintainability score is weak: a fair maintainability score needs the product view, which means access to the code, and I do not have that.

## Task 2: Trade-off Recommendation

**Weak characteristic:** Performance Efficiency (battery use during navigation)

**Proposed improvement:** a "battery saver" navigation mode that updates the GPS position less often and draws a simpler map without 3D buildings or live traffic colours.

**Trade-off:** This would clearly improve performance efficiency, because the phone would use less power and processor time. However, it would cost some **functional suitability** and **reliability**. With fewer GPS updates, the blue dot would move less smoothly and a turn instruction might come a few seconds late, which is a real problem at a busy junction. Removing live traffic colours would also make route choices less accurate.

**Recommendation:** I think the trade-off is worth making, but only as an **optional mode** that switches on automatically when the battery falls below 20%, and not as the default. When the battery is low, the most important goal is to reach the destination before the phone dies, so a slightly late instruction is better than a dead phone and no map at all. When the battery is healthy, users should keep the full-accuracy mode. The app should also show clearly when battery saver is on, so that users understand why the map looks simpler.
