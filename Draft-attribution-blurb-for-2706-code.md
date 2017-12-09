From KevinL (over Discord):

> I would like to add some boilerplate to our code, asking that we be attributed if other teams use code that we've written. Would love to know if any of that stuff is being used by anyone else.

Here is a working draft of this blurb, eventually to be put at the top of each repo's main **readme.md**:

    # MCMergeManager

    ## Attribution and license

    An Android app to make scouting FRC matches entirely digital and make paper scouting a think of the past! This code was written for the FIRST Robotics Competition by Team 2706: Merge Robotics.

    We release our software under the MIT license in the hopes that other teams use and/or modify our software.

    Our one request is that if you do find our code helpful, please send us an email at frc2706@owcrobots.ca letting us know. We love to hear when we've helped somebody, and we'd like to be able to measure our impact on the community.

    Thanks, and enjoy!

    Team contact: frc2706@owcrobots.ca, Supervising mentor: [Mike Ounsworth](https://github.com/ounsworth)





***
### Open Source License

We should also add a legally-binding open source license to our code, basically giving people the legal right to use and/or modify our code. Github has put together a site comparing the different licenses. https://choosealicense.com/licenses/

Here is a guide to adding a license file to your github project: https://help.github.com/articles/adding-a-license-to-a-repository/

Justin chose to go with the MIT license.

#### Discussion:

[MikeO] I propose the MIT license. It's the "least restrictive" in the sense that anyone is free to use or modify our code and basically use it in any way they like. The more restrictive licenses also require than anyone taking and modifying our code also publish their changes under an open source license. (I worry for FRC that some team gets in legal trouble for using our code without publishing their changes).

[MikeO] The discussion on Discord seemed to favour Apache 2.0 (George and Finlay, since that's what most companies use because it has Trademark protection that MIT does not).