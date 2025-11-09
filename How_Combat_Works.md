# How Combat Works

{{Languages|How_Combat_Works}}

The following diagram shows when combat triggers are triggered. See the [Triggers](Triggers.md) page for more information on each trigger.


<tt>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[@HitTry](@HitTry.md) (attacker)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\<br />
[@Hit](@Hit.md) (attacker)&nbsp;&nbsp;&nbsp;&nbsp;[@HitMiss](@HitMiss.md) (attacker)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|<br />
[@Damage](@Damage.md) (weapon)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|<br />
[@HitParry](@HitParry.md) (victim)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|<br />
[@GetHit](@GetHit.md) (victim)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|<br />
[@Damage](@Damage.md) (armor)<br /></tt>


Thanks to Moe for posting this.

NOTE: HITCHECK was added too. page need to be create

[Category:Articles](Category:Articles.md)