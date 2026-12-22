# Lookalikes
A Lookalike is a lightweight, performant version of your avatar, generated on our servers. It needs no setup in the CCK.

All avatars get a Lookalike by default. You can [turn it off](#show-my-lookalike-to-others) for each of your avatars, in
game or on the Community Hub.

Other players see your Lookalike when your avatar is still downloading, distance-hidden, blocked by their content filter
or not available on their platform. It is not shown to players who hid your avatar themselves, or who block one of its
[Content Tags](../content-tags.md).

<figure markdown="span">
  ![Original avatar next to its three Lookalike LODs](images/lookalikes/lookalike-lods.webp)
  <figcaption>Original avatar and the three LODs of its Lookalike</figcaption>
</figure>

## Lookalike Settings
In game, open the details of an avatar **you uploaded** and click **Lookalike**. The same settings are on the page of
your avatar on the [Community Hub](https://hub.chilloutvr.net/).

![Lookalike menu in game](images/lookalikes/lookalike-menu.png)

##### Show my Lookalike to others
Turns your Lookalike on or off for other players. While it is off they see the default fallback.

##### My Lookalike has none of my avatar's tags
Turn this on if the Content Tags of your avatar do not apply to the Lookalike. Players who block those tags will then
see it. This only matters if your avatar has Content Tags.

!!! warning
    This is turned off again after every bake. Check the new Lookalike before you turn it back on.

##### Wear Lookalike (In game)
Lets you wear the Lookalike locally. Other players see a test avatar.

##### Request bake (Hub)
Queues a new bake. Only available after uploading a new version of your avatar.

## Baking
The first upload of an avatar is baked automatically. Updates are not, so request a new bake on the Hub if you changed
how your avatar looks. If your avatar fails to bake, other players see the default fallback instead.

Lookalikes are baked from the PC version of your avatar, so you need to upload one to get a Lookalike. Players on Android
see the Lookalike if your avatar has no Android version.

Your avatar has to be processed by our servers before it can be baked. If you uploaded an update and the Hub does not let
you request a bake, wear the avatar in game first.

!!! warning
    Your default [AAS](../components/cvr-avatar.md#advanced-avatar-setting) profile should always be fine to bake. We may
    have to rebake Lookalikes when we update the baker, and that always uses the latest version of your avatar.

## Limitations
The baker renders your avatar from many angles, removes every triangle that was never visible and bakes the rest to a
single texture. Anything that depends on the camera angle can bake poorly:

- Matcaps, rim lighting and very shiny materials can leave white splotches.
- Billboards end up smeared or facing the wrong way.
- Fur shaders look thin or patchy.
- Tessellation and other shaders that move or add geometry can leave holes.

The baker does a cleanup pass for shiny materials and handles shader discards like UDIM Discard. Most avatars come out
fine, but some artifacts may still be left.

There is currently no way to change how your avatar is baked. If the result is not usable, turn off
**Show my Lookalike to others**.

## FAQ

??? question "Do I need to update my old avatars to get a Lookalike?"
    No. Avatars from before Lookalikes were added are baked the next time someone wears them.

??? question "What do I do if my avatar fails to bake?"
    Contact us at [team@chilloutvr.net](mailto:team@chilloutvr.net) and we can look into it.

??? question "Does my Lookalike have to be SFW?"
    Yes. If your default AAS profile is not SFW, change it before you upload the avatar. If it was already baked, turn the
    Lookalike off, upload a fixed version and request a new bake.

    We disable unsuitable Lookalikes when we come across them or when they are reported to us.

??? question "Does my generic avatar bake?"
    Yes. Generic avatars will also bake.

??? question "Can I choose whose Lookalikes I see?"
    Yes, with **Show Lookalikes for** in the Content Filters settings. You can set it to Nobody, Friends or Everyone.

    You can also force a player into their Lookalike on your end. Select them in the quick menu and set
    **Avatar Visibility** to **Lookalike**.