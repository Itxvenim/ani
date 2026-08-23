<!DOCTYPE html>
<html lang="en">

<head>

    <meta charset="UTF-8">

    <meta
        name="viewport"
        content="width=device-width, initial-scale=1.0"
    >

    <meta
        name="theme-color"
        content="#0b1224"
    >

    <title>Our First Anniversary — Sadaf ❤️</title>


    <!-- Elegant Anniversary Fonts -->

    <link
        rel="preconnect"
        href="https://fonts.googleapis.com"
    >

    <link
        rel="preconnect"
        href="https://fonts.gstatic.com"
        crossorigin
    >

    <link
        href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@400;500;600;700&family=DM+Sans:wght@400;500;600&display=swap"
        rel="stylesheet"
    >


    <style>

        /* ==================================================
           GLOBAL
        ================================================== */

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;

            -webkit-tap-highlight-color:
                transparent;
        }


        html,
        body {
            width: 100%;
            min-height: 100%;
        }


        body {

            overflow: hidden;

            background:
                #0b1224;

            color:
                #f8f2e8;

            font-family:
                "DM Sans",
                Arial,
                sans-serif;

            -webkit-font-smoothing:
                antialiased;

            text-rendering:
                optimizeLegibility;
        }


        button {

            font-family:
                "DM Sans",
                Arial,
                sans-serif;

            border: none;

            outline: none;

            cursor: pointer;

            -webkit-user-select: none;
            user-select: none;

            touch-action:
                manipulation;
        }


        /* ==================================================
           MAIN APP
        ================================================== */

        .anniversary-app {

            position: fixed;

            inset: 0;

            width: 100%;
            height: 100%;

            overflow: hidden;

            background:

                radial-gradient(
                    circle at 50% 18%,
                    rgba(211, 171, 103, 0.12),
                    transparent 28%
                ),

                radial-gradient(
                    circle at 10% 80%,
                    rgba(181, 93, 121, 0.11),
                    transparent 32%
                ),

                radial-gradient(
                    circle at 92% 65%,
                    rgba(91, 111, 168, 0.11),
                    transparent 30%
                ),

                #0b1224;
        }


        /* ==================================================
           CINEMATIC GLOW
        ================================================== */

        .anniversary-glow {

            position:
                absolute;

            border-radius:
                50%;

            filter:
                blur(65px);

            pointer-events:
                none;

            opacity:
                0.65;
        }


        .anniversary-glow.one {

            width:
                260px;

            height:
                260px;

            left:
                -100px;

            top:
                4%;

            background:
                rgba(189, 94, 125, 0.13);

            animation:
                glowDriftOne
                8s
                ease-in-out
                infinite;
        }


        .anniversary-glow.two {

            width:
                280px;

            height:
                280px;

            right:
                -110px;

            bottom:
                2%;

            background:
                rgba(211, 171, 103, 0.09);

            animation:
                glowDriftTwo
                9s
                ease-in-out
                infinite;
        }


        /* ==================================================
           STARS / DUST
        ================================================== */

        .anniversary-stars {

            position:
                absolute;

            inset:
                0;

            pointer-events:
                none;
        }


        .anniversary-stars span {

            position:
                absolute;

            color:
                rgba(239, 216, 170, 0.72);

            opacity:
                0;

            animation:
                starTwinkle
                4s
                ease-in-out
                infinite;
        }


        .anniversary-stars span:nth-child(1) {

            left:
                9%;

            top:
                14%;
        }


        .anniversary-stars span:nth-child(2) {

            right:
                12%;

            top:
                18%;

            animation-delay:
                1s;
        }


        .anniversary-stars span:nth-child(3) {

            left:
                17%;

            bottom:
                20%;

            animation-delay:
                2s;
        }


        .anniversary-stars span:nth-child(4) {

            right:
                14%;

            bottom:
                16%;

            animation-delay:
                1.5s;
        }


        .anniversary-stars span:nth-child(5) {

            left:
                48%;

            top:
                8%;

            animation-delay:
                2.7s;
        }


        .anniversary-stars span:nth-child(6) {

            right:
                34%;

            bottom:
                10%;

            animation-delay:
                3.2s;
        }


        /* ==================================================
           FLOATING HEARTS
        ================================================== */

        .floating-hearts {

            position:
                absolute;

            inset:
                0;

            pointer-events:
                none;
        }


        .floating-hearts span {

            position:
                absolute;

            bottom:
                -40px;

            color:
                rgba(198, 112, 143, 0.55);

            opacity:
                0;

            animation:
                heartFloat
                10s
                linear
                infinite;
        }


        .floating-hearts span:nth-child(1) {

            left:
                7%;

            font-size:
                17px;

            animation-delay:
                0s;
        }


        .floating-hearts span:nth-child(2) {

            left:
                27%;

            font-size:
                13px;

            animation-delay:
                2.2s;
        }


        .floating-hearts span:nth-child(3) {

            left:
                53%;

            font-size:
                20px;

            animation-delay:
                4.7s;
        }


        .floating-hearts span:nth-child(4) {

            left:
                78%;

            font-size:
                15px;

            animation-delay:
                1.4s;
        }


        .floating-hearts span:nth-child(5) {

            left:
                92%;

            font-size:
                21px;

            animation-delay:
                5.3s;
        }


        /* ==================================================
           PAGE 1
        ================================================== */

        .anniversary-page {

            position:
                absolute;

            inset:
                0;

            z-index:
                10;

            display:
                flex;

            align-items:
                center;

            justify-content:
                center;

            padding:
                18px;

            overflow-y:
                auto;

            overflow-x:
                hidden;

            -webkit-overflow-scrolling:
                touch;

            overscroll-behavior:
                contain;
        }


        /* ==================================================
           MAIN CARD
        ================================================== */

        .anniversary-card {

            position:
                relative;

            width:
                100%;

            max-width:
                470px;

            margin:
                auto;

            padding:
                30px
                20px
                28px;

            text-align:
                center;

            border:
                1px solid
                rgba(223, 190, 125, 0.17);

            border-radius:
                28px;

            background:

                linear-gradient(
                    145deg,
                    rgba(255,255,255,0.055),
                    rgba(255,255,255,0.018)
                );

            backdrop-filter:
                blur(16px);

            -webkit-backdrop-filter:
                blur(16px);

            box-shadow:

                0 30px 90px
                rgba(0,0,0,0.42),

                inset 0 1px 0
                rgba(255,255,255,0.035);

            animation:
                cardEntrance
                1.2s
                cubic-bezier(.22,1,.36,1);
        }


        /* ==================================================
           YEAR BADGE
        ================================================== */

        .anniversary-badge {

            display:
                inline-flex;

            align-items:
                center;

            justify-content:
                center;

            gap:
                8px;

            padding:
                7px
                12px;

            border:
                1px solid
                rgba(218, 185, 119, 0.18);

            border-radius:
                999px;

            background:
                rgba(218,185,119,0.045);

            color:
                #d9bd83;

            font-size:
                9px;

            letter-spacing:
                2.5px;

            text-transform:
                uppercase;
        }


        .anniversary-badge .dot {

            width:
                5px;

            height:
                5px;

            border-radius:
                50%;

            background:
                #d9bd83;

            box-shadow:
                0 0 10px
                rgba(217,189,131,0.55);
        }


        /* ==================================================
           TOP SYMBOL
        ================================================== */

        .anniversary-symbol {

            width:
                76px;

            height:
                76px;

            margin:
                22px
                auto
                17px;

            display:
                flex;

            align-items:
                center;

            justify-content:
                center;

            border-radius:
                50%;

            border:
                1px solid
                rgba(218,185,119,0.18);

            background:
                radial-gradient(
                    circle,
                    rgba(218,185,119,0.10),
                    rgba(218,185,119,0.02)
                );

            color:
                #e4c991;

            font-family:
                "Cormorant Garamond",
                Georgia,
                serif;

            font-size:
                34px;

            animation:
                symbolPulse
                2.8s
                ease-in-out
                infinite;
        }


        /* ==================================================
           TITLE
        ================================================== */

        .anniversary-card h1 {

            font-family:
                "Cormorant Garamond",
                Georgia,
                serif;

            font-size:
                clamp(
                    42px,
                    12vw,
                    64px
                );

            line-height:
                0.92;

            font-weight:
                500;

            letter-spacing:
                -1px;

            color:
                #f8f0e1;

            text-shadow:
                0 0 24px
                rgba(218,185,119,0.07);
        }


        .anniversary-card h1 span {

            display:
                block;

            margin-top:
                10px;

            color:
                #d5a46f;

            font-size:
                0.74em;

            font-style:
                italic;
        }


        /* ==================================================
           SUBTITLE
        ================================================== */

        .anniversary-subtitle {

            margin-top:
                18px;

            color:
                #bdaeb0;

            font-size:
                12px;

            line-height:
                1.8;

            letter-spacing:
                0.3px;
        }


        /* ==================================================
           STORY PANEL
        ================================================== */

        .story-panel {

            margin-top:
                25px;

            padding:
                23px
                18px
                24px;

            border:
                1px solid
                rgba(255,255,255,0.07);

            border-radius:
                20px;

            background:
                rgba(255,255,255,0.025);

            text-align:
                left;
        }


        .story-panel-label {

            display:
                flex;

            align-items:
                center;

            gap:
                8px;

            margin-bottom:
                15px;

            color:
                #d5b77e;

            font-size:
                9px;

            letter-spacing:
                2.5px;

            text-transform:
                uppercase;
        }


        .story-panel-label::before {

            content:
                "";

            width:
                23px;

            height:
                1px;

            background:
                #d5b77e;
        }


        .story-text {

            color:
                #d4c8cd;

            font-size:
                13px;

            line-height:
                2;

            white-space:
                pre-line;
        }


        .story-text .highlight {

            color:
                #e7c38a;
        }


        /* ==================================================
           CONTINUE BUTTON
        ================================================== */

        .anniversary-next {

            width:
                100%;

            min-height:
                57px;

            margin-top:
                22px;

            border:
                1px solid
                rgba(218,185,119,0.22);

            border-radius:
                15px;

            background:

                linear-gradient(
                    135deg,
                    rgba(190,105,139,0.14),
                    rgba(218,185,119,0.09)
                );

            color:
                #f5ecdf;

            font-size:
                10px;

            letter-spacing:
                2px;

            transition:
                transform .2s ease,
                background .3s ease,
                box-shadow .3s ease;
        }


        .anniversary-next:active {

            transform:
                scale(.97);
        }


        /* ==================================================
           ANIMATIONS
        ================================================== */

        @keyframes cardEntrance {

            from {
                opacity:
                    0;

                transform:
                    translateY(30px)
                    scale(.95);
            }

            to {
                opacity:
                    1;

                transform:
                    translateY(0)
                    scale(1);
            }
        }


        @keyframes symbolPulse {

            0%,
            100% {

                transform:
                    scale(1);

                box-shadow:
                    0 0 20px
                    rgba(218,185,119,0.04);
            }

            50% {

                transform:
                    scale(1.08);

                box-shadow:
                    0 0 38px
                    rgba(218,185,119,0.10);
            }
        }


        @keyframes glowDriftOne {

            0%,
            100% {

                transform:
                    translate(0,0)
                    scale(1);
            }

            50% {

                transform:
                    translate(35px,22px)
                    scale(1.18);
            }
        }


        @keyframes glowDriftTwo {

            0%,
            100% {

                transform:
                    translate(0,0)
                    scale(1);
            }

            50% {

                transform:
                    translate(-40px,-30px)
                    scale(1.16);
            }
        }


        @keyframes starTwinkle {

            0%,
            100% {

                opacity:
                    0;

                transform:
                    scale(.5)
                    rotate(0deg);
            }

            35% {

                opacity:
                    1;
            }

            60% {

                opacity:
                    .25;

                transform:
                    scale(1.3)
                    rotate(90deg);
            }

            82% {

                opacity:
                    .85;
            }
        }


        @keyframes heartFloat {

            0% {

                opacity:
                    0;

                transform:
                    translateY(0)
                    scale(.7)
                    rotate(0deg);
            }

            15% {

                opacity:
                    .45;
            }

            100% {

                opacity:
                    0;

                transform:
                    translateY(-118vh)
                    scale(1.12)
                    rotate(16deg);
            }
        }


        /* ==================================================
           MOBILE
        ================================================== */

        @media (max-width: 390px) {

            .anniversary-page {

                padding:
                    12px;
            }


            .anniversary-card {

                padding:
                    25px
                    15px
                    22px;

                border-radius:
                    23px;
            }


            .anniversary-symbol {

                width:
                    68px;

                height:
                    68px;

                margin-top:
                    18px;
            }


            .story-panel {

                padding:
                    19px
                    15px
                    20px;
            }


            .story-text {

                font-size:
                    12px;

                line-height:
                    1.9;
            }

        }


        @media (max-width: 350px) {

            .anniversary-card h1 {

                font-size:
                    38px;
            }


            .anniversary-subtitle {

                font-size:
                    11px;
            }


            .story-text {

                font-size:
                    11.5px;
            }

        }


        @media (min-width: 700px) {

            .anniversary-page {

                padding:
                    35px;
            }


            .anniversary-card {

                padding:
                    42px
                    34px
                    34px;
            }


            .story-panel {

                padding:
                    27px
                    24px;
            }


            .story-text {

                font-size:
                    14px;
            }


            .anniversary-next:hover {

                background:

                    linear-gradient(
                        135deg,
                        rgba(190,105,139,0.22),
                        rgba(218,185,119,0.16)
                    );

                box-shadow:
                    0 0 30px
                    rgba(218,185,119,0.06);
            }

        }

    </style>

</head>


<body>


    <main
        class="anniversary-app"
        id="anniversaryApp"
    >


        <!-- Ambient Background -->

        <div
            class="anniversary-glow one"
        ></div>

        <div
            class="anniversary-glow two"
        ></div>


        <!-- Stars -->

        <div class="anniversary-stars">

            <span>✦</span>
            <span>✧</span>
            <span>✦</span>
            <span>♡</span>
            <span>✦</span>
            <span>✧</span>

        </div>


        <!-- Floating Hearts -->

        <div class="floating-hearts">

            <span>♡</span>
            <span>♡</span>
            <span>♡</span>
            <span>♡</span>
            <span>♡</span>

        </div>


        <!-- ==================================================
             PAGE 1
        ================================================== -->

        <section
            class="anniversary-page"
            id="anniversaryPage1"
        >

            <div class="anniversary-card">


                <div class="anniversary-badge">

                    <span class="dot"></span>

                    OUR FIRST ANNIVERSARY

                    <span class="dot"></span>

                </div>


                <div class="anniversary-symbol">

                    ∞

                </div>


                <h1>

                    One Year

                    <span>
                        With Sadaf ❤️
                    </span>

                </h1>


                <p class="anniversary-subtitle">

                    Some stories begin quietly...
                    <br>

                    ours began with friendship,
                    and somehow became something
                    much more beautiful. ✨

                </p>


                <div class="story-panel">

                    <div class="story-panel-label">

                        Chapter One
                        ·
                        How It All Began

                    </div>


                    <p class="story-text">

We started as friends, sharing random बातें and talking about everything. 🫶🏻💬

We could tell each other anything, and somewhere along the way, without even realizing it, friendship slowly turned into love. ❤️

I still don't know exactly when it happened—when you became so important to me, when your happiness started feeling like mine, and when your presence became a part of my life. 🥹🌙

Then, on <span class="highlight">25 August</span>, I finally told you what was in my heart. 💌❤️

After that, my life changed in the most beautiful way. ✨ You brought a different kind of sweetness into my life and made it feel more complete. 🌷

I always want to listen to you, to hear every little thing you want to share. 🥹🎧 And whenever I meet you, my heart never feels completely satisfied—no matter how many hours we spend together, those hours feel like only a few minutes. ⏳❤️

Every moment with you passes too quickly, because being with you is something I can never get enough of. 🫶🏻💗

And when I look back at where we started and where we are today, I still smile... because somewhere between random conversations, silly बातें, little moments and countless memories, I found someone who slowly became one of the most beautiful parts of my life. ❤️‍🩹✨

                    </p>

                </div>


                <button
                    class="anniversary-next"
                    id="anniversaryNext1"
                >

                    CONTINUE OUR STORY
                    →
                    💗

                </button>


            </div>

        </section>
            <!-- ==================================================
         PAGE 2 : GRATITUDE
    ================================================== -->

    <section
        class="anniversary-page gratitude-page"
        id="anniversaryPage2"
    >

        <div class="gratitude-orb gratitude-orb-one"></div>
        <div class="gratitude-orb gratitude-orb-two"></div>


        <div class="gratitude-particles">

            <span>✦</span>
            <span>♡</span>
            <span>✧</span>
            <span>♡</span>
            <span>✦</span>
            <span>🤍</span>

        </div>


        <div class="gratitude-card">

            <div class="gratitude-label">
                CHAPTER TWO • GRATITUDE
            </div>


            <div class="gratitude-symbol">
                ♡
            </div>


            <h2>
                Thank You,
                <span>Sadaf</span> 🤍
            </h2>


            <div class="gratitude-divider"></div>


            <p class="gratitude-text">

I am truly grateful to you for always being there for me and supporting me through every difficult moment. 🤍🫶🏻

You have done so much for me, and I can never fully express how thankful I am to have you in my life. 🥹❤️

In this world, nothing is more important to me than you. 🌙

You are my first priority, and honestly, I don't want anyone better than you because, for me, you are already perfect. ✨🤍

I don't need perfection from anyone else when I have you. I don't need someone who is perfect according to the world, because you are exactly the person who feels perfect to me. ❤️‍🩹

You are exactly who I want, exactly who I need, and exactly who is perfect for me. 🫶🏻💗

There are so many things I could say about you, but sometimes words still feel too small for what I actually feel. 🥹

Thank you for listening to me, for understanding me, for staying beside me, and for being there even when things weren't easy. 🤍

Thank you for every little thing you have done, for every conversation, every moment, every smile, every bit of support, and every memory that has slowly become a part of our story. 🌷✨

When life feels difficult, knowing that you are there makes everything feel a little lighter. And when life is beautiful, having you beside me makes those beautiful moments even more special. ❤️

I don't want a different person. I don't want someone “better.” I simply want <span class="gold-highlight">you</span>. 🤍

Because somehow, you became the person my heart chose without asking permission. 🥹❤️

And today, after everything we've shared, I just want you to know one simple thing...

I am genuinely thankful that you are in my life. 💗

            </p>


            <div
                class="gratitude-ending"
                id="gratitudeEnding"
            >

                You are not just someone I love...
                <br>

                <span>
                    you are someone I am deeply grateful for. 🤍
                </span>

            </div>


            <button
                class="gratitude-next"
                id="gratitudeNext"
            >

                NEXT CHAPTER
                ✦

            </button>

        </div>

    </section>


    <style>

        /* ==================================================
           PAGE 2
        ================================================== */

        .gratitude-page {

            opacity:
                0;

            visibility:
                hidden;

            pointer-events:
                none;

            background:

                radial-gradient(
                    circle at 50% 22%,
                    rgba(218,185,119,0.10),
                    transparent 30%
                ),

                radial-gradient(
                    circle at 12% 82%,
                    rgba(189,94,125,0.10),
                    transparent 30%
                ),

                #0b1224;

            transition:

                opacity
                1s
                ease,

                visibility
                1s
                ease;
        }


        .gratitude-page.active {

            opacity:
                1;

            visibility:
                visible;

            pointer-events:
                auto;
        }


        .gratitude-card {

            position:
                relative;

            z-index:
                5;

            width:
                100%;

            max-width:
                500px;

            margin:
                auto;

            padding:
                30px
                19px
                32px;

            text-align:
                center;

            border:
                1px solid
                rgba(223,190,125,0.15);

            border-radius:
                27px;

            background:

                linear-gradient(
                    145deg,
                    rgba(255,255,255,0.055),
                    rgba(255,255,255,0.018)
                );

            backdrop-filter:
                blur(16px);

            -webkit-backdrop-filter:
                blur(16px);

            box-shadow:

                0 30px 95px
                rgba(0,0,0,0.44),

                inset
                0 1px 0
                rgba(255,255,255,0.035);

            animation:
                gratitudeCardEntrance
                1.15s
                cubic-bezier(.22,1,.36,1);
        }


        .gratitude-label {

            font-size:
                9px;

            letter-spacing:
                3px;

            color:
                #d5b87c;

            margin-bottom:
                17px;
        }


        .gratitude-symbol {

            width:
                70px;

            height:
                70px;

            margin:
                0
                auto
                17px;

            display:
                flex;

            align-items:
                center;

            justify-content:
                center;

            border-radius:
                50%;

            border:
                1px solid
                rgba(218,185,119,0.17);

            background:
                rgba(218,185,119,0.045);

            color:
                #e3c98f;

            font-family:
                "Cormorant Garamond",
                Georgia,
                serif;

            font-size:
                34px;

            animation:
                gratitudeSymbol
                3s
                ease-in-out
                infinite;
        }


        .gratitude-card h2 {

            font-family:
                "Cormorant Garamond",
                Georgia,
                serif;

            font-size:
                clamp(
                    34px,
                    10vw,
                    52px
                );

            line-height:
                1;

            font-weight:
                500;

            color:
                #f8f1e6;
        }


        .gratitude-card h2 span {

            color:
                #d3a06b;

            font-style:
                italic;
        }


        .gratitude-divider {

            width:
                48px;

            height:
                1px;

            margin:
                20px
                auto
                23px;

            background:

                linear-gradient(
                    90deg,
                    transparent,
                    #d3b47d,
                    transparent
                );
        }


        .gratitude-text {

            text-align:
                left;

            color:
                #d3c7cb;

            font-size:
                13px;

            line-height:
                2;

            white-space:
                pre-line;
        }


        .gold-highlight {

            color:
                #e5c27d;
        }


        .gratitude-ending {

            margin-top:
                24px;

            padding-top:
                20px;

            border-top:
                1px solid
                rgba(255,255,255,0.06);

            color:
                #baa6ad;

            font-family:
                "Cormorant Garamond",
                Georgia,
                serif;

            font-size:
                20px;

            line-height:
                1.3;
        }


        .gratitude-ending span {

            color:
                #d6b57f;
        }


        .gratitude-next {

            width:
                100%;

            min-height:
                57px;

            margin-top:
                24px;

            border:
                1px solid
                rgba(218,185,119,0.22);

            border-radius:
                15px;

            background:

                linear-gradient(
                    135deg,
                    rgba(190,105,139,0.14),
                    rgba(218,185,119,0.08)
                );

            color:
                #f7eddf;

            font-size:
                10px;

            letter-spacing:
                2px;

            transition:
                transform
                .2s
                ease,

                background
                .3s
                ease,

                box-shadow
                .3s
                ease;
        }


        .gratitude-next:active {

            transform:
                scale(.97);
        }


        /* ==================================================
           BACKGROUND PARTICLES
        ================================================== */

        .gratitude-orb {

            position:
                absolute;

            border-radius:
                50%;

            filter:
                blur(65px);

            pointer-events:
                none;
        }


        .gratitude-orb-one {

            width:
                250px;

            height:
                250px;

            left:
                -90px;

            top:
                10%;

            background:
                rgba(189,94,125,0.09);

            animation:
                gratitudeOrbOne
                8s
                ease-in-out
                infinite;
        }


        .gratitude-orb-two {

            width:
                280px;

            height:
                280px;

            right:
                -105px;

            bottom:
                4%;

            background:
                rgba(218,185,119,0.07);

            animation:
                gratitudeOrbTwo
                9s
                ease-in-out
                infinite;
        }


        .gratitude-particles {

            position:
                absolute;

            inset:
                0;

            pointer-events:
                none;
        }


        .gratitude-particles span {

            position:
                absolute;

            color:
                rgba(230,204,159,0.55);

            opacity:
                0;

            animation:
                gratitudeSpark
                4s
                ease-in-out
                infinite;
        }


        .gratitude-particles span:nth-child(1) {

            left:
                8%;

            top:
                14%;
        }


        .gratitude-particles span:nth-child(2) {

            right:
                10%;

            top:
                19%;

            animation-delay:
                1s;
        }


        .gratitude-particles span:nth-child(3) {

            left:
                13%;

            bottom:
                20%;

            animation-delay:
                2s;
        }


        .gratitude-particles span:nth-child(4) {

            right:
                12%;

            bottom:
                16%;

            animation-delay:
                1.5s;
        }


        .gratitude-particles span:nth-child(5) {

            left:
                48%;

            top:
                8%;

            animation-delay:
                2.6s;
        }


        .gratitude-particles span:nth-child(6) {

            right:
                32%;

            bottom:
                10%;

            animation-delay:
                3.1s;
        }


        /* ==================================================
           ANIMATIONS
        ================================================== */

        @keyframes gratitudeCardEntrance {

            from {

                opacity:
                    0;

                transform:
                    translateY(28px)
                    scale(.95);
            }

            to {

                opacity:
                    1;

                transform:
                    translateY(0)
                    scale(1);
            }
        }


        @keyframes gratitudeSymbol {

            0%,
            100% {

                transform:
                    scale(1);

                box-shadow:
                    0 0 20px
                    rgba(218,185,119,0.03);
            }

            50% {

                transform:
                    scale(1.08);

                box-shadow:
                    0 0 38px
                    rgba(218,185,119,0.09);
            }
        }


        @keyframes gratitudeOrbOne {

            0%,
            100% {

                transform:
                    translate(0,0)
                    scale(1);
            }

            50% {

                transform:
                    translate(40px,25px)
                    scale(1.18);
            }
        }


        @keyframes gratitudeOrbTwo {

            0%,
            100% {

                transform:
                    translate(0,0)
                    scale(1);
            }

            50% {

                transform:
                    translate(-35px,-28px)
                    scale(1.16);
            }
        }


        @keyframes gratitudeSpark {

            0%,
            100% {

                opacity:
                    0;

                transform:
                    scale(.5)
                    rotate(0deg);
            }

            35% {

                opacity:
                    1;
            }

            60% {

                opacity:
                    .25;

                transform:
                    scale(1.25)
                    rotate(90deg);
            }

            80% {

                opacity:
                    .8;
            }
        }


        /* ==================================================
           MOBILE
        ================================================== */

        @media (max-width: 390px) {

            .gratitude-card {

                padding:
                    25px
                    15px
                    27px;
            }


            .gratitude-text {

                font-size:
                    12px;

                line-height:
                    1.9;
            }


            .gratitude-ending {

                font-size:
                    18px;
            }
        }


        @media (min-width: 700px) {

            .gratitude-card {

                padding:
                    42px
                    30px
                    34px;
            }


            .gratitude-text {

                font-size:
                    14px;
            }


            .gratitude-next:hover {

                background:

                    linear-gradient(
                        135deg,
                        rgba(190,105,139,0.22),
                        rgba(218,185,119,0.15)
                    );

                box-shadow:
                    0 0 30px
                    rgba(218,185,119,0.06);
            }
        }

    </style>


    <script>

        const anniversaryPage1 =
            document.getElementById(
                "anniversaryPage1"
            );


        const anniversaryPage2 =
            document.getElementById(
                "anniversaryPage2"
            );


        const anniversaryNext1 =
            document.getElementById(
                "anniversaryNext1"
            );


        const gratitudeNext =
            document.getElementById(
                "gratitudeNext"
            );


        /*
            PAGE 1 → PAGE 2
        */

        anniversaryNext1.addEventListener(
            "click",
            function () {

                anniversaryPage1.style.transition =
                    "opacity .9s ease, transform .9s ease";


                anniversaryPage1.style.opacity =
                    "0";


                anniversaryPage1.style.transform =
                    "scale(.97)";


                setTimeout(
                    function () {

                        anniversaryPage1.style.visibility =
                            "hidden";


                        anniversaryPage1.style.pointerEvents =
                            "none";


                        anniversaryPage2.classList.add(
                            "active"
                        );


                        anniversaryPage2.scrollTop =
                            0;

                    },
                    900
                );

            }
        );


        /*
            PAGE 2 → NEXT PAGE
            Actual third page will be added
            in Part 3.
        */

        gratitudeNext.addEventListener(
            "click",
            function () {

                anniversaryPage2.style.transition =
                    "opacity .9s ease, transform .9s ease";


                anniversaryPage2.style.opacity =
                    "0";


                anniversaryPage2.style.transform =
                    "scale(.97)";


                setTimeout(
                    function () {

                        anniversaryPage2.style.visibility =
                            "hidden";


                        anniversaryPage2.style.pointerEvents =
                            "none";

                    },
                    900
                );

            }
        );

    </script>
        <!-- ==================================================
         PAGE 3 : TEN CLICK LOVE GAME
    ================================================== -->

    <section
        class="anniversary-page love-game-page"
        id="anniversaryPage3"
    >

        <div class="love-game-orb love-orb-one"></div>
        <div class="love-game-orb love-orb-two"></div>


        <div class="love-game-stars">

            <span>✦</span>
            <span>♡</span>
            <span>✧</span>
            <span>♡</span>
            <span>✦</span>
            <span>🤍</span>
            <span>✧</span>

        </div>


        <div class="love-game-card">

            <div class="love-game-label">
                CHAPTER THREE • JUST FOR YOU
            </div>


            <div class="love-game-counter">

                <strong id="loveClickNumber">
                    00
                </strong>

                <span>
                    / 10
                </span>

            </div>


            <div
                class="love-reveal-box"
                id="loveRevealBox"
            >

                <div class="love-reveal-ring ring-one"></div>
                <div class="love-reveal-ring ring-two"></div>


                <div
                    class="love-reveal-icon"
                    id="loveRevealIcon"
                >
                    ♡
                </div>


                <div
                    class="love-reveal-text"
                    id="loveRevealText"
                >
                    Tap the button...
                </div>

            </div>


            <p
                class="love-game-hint"
                id="loveGameHint"
            >

                Is baar bas 10 baar click karna hai... 🥹🤍
                <br>
                Har click par mere dil ki ek baat milegi.

            </p>


            <button
                class="love-click-button"
                id="loveClickButton"
            >

                TAP FOR MY WORD 🤍

            </button>


            <div
                class="love-game-complete"
                id="loveGameComplete"
            >

                10 / 10
                <br>

                <span>
                    Sab words sirf Sadaf ke liye. ❤️
                </span>

            </div>


            <button
                class="love-game-next"
                id="loveGameNext"
            >

                OPEN THE NEXT CHAPTER
                ✦

            </button>

        </div>

    </section>


    <style>

        /* ==================================================
           PAGE 3
        ================================================== */

        .love-game-page {

            opacity:
                0;

            visibility:
                hidden;

            pointer-events:
                none;

            background:

                radial-gradient(
                    circle at 50% 23%,
                    rgba(218,185,119,0.10),
                    transparent 31%
                ),

                radial-gradient(
                    circle at 12% 82%,
                    rgba(189,94,125,0.11),
                    transparent 30%
                ),

                #0b1224;

            transition:

                opacity
                1s
                ease,

                visibility
                1s
                ease;
        }


        .love-game-page.active {

            opacity:
                1;

            visibility:
                visible;

            pointer-events:
                auto;
        }


        .love-game-card {

            position:
                relative;

            z-index:
                5;

            width:
                100%;

            max-width:
                470px;

            margin:
                auto;

            padding:
                28px
                18px
                30px;

            text-align:
                center;

            border:
                1px solid
                rgba(223,190,125,0.16);

            border-radius:
                28px;

            background:

                linear-gradient(
                    145deg,
                    rgba(255,255,255,0.055),
                    rgba(255,255,255,0.018)
                );

            backdrop-filter:
                blur(16px);

            -webkit-backdrop-filter:
                blur(16px);

            box-shadow:

                0 30px 90px
                rgba(0,0,0,0.45),

                inset
                0 1px 0
                rgba(255,255,255,0.035);

            animation:
                loveGameEntrance
                1.1s
                cubic-bezier(.22,1,.36,1);
        }


        .love-game-label {

            font-size:
                9px;

            letter-spacing:
                3px;

            color:
                #d5b77e;

            margin-bottom:
                16px;
        }


        /* ==================================================
           COUNTER
        ================================================== */

        .love-game-counter {

            display:
                flex;

            align-items:
                baseline;

            justify-content:
                center;

            gap:
                4px;

            margin-bottom:
                12px;
        }


        .love-game-counter strong {

            font-family:
                "Cormorant Garamond",
                Georgia,
                serif;

            font-size:
                45px;

            font-weight:
                500;

            color:
                #dfc48d;

            text-shadow:
                0 0 20px
                rgba(218,185,119,0.08);
        }


        .love-game-counter span {

            font-size:
                12px;

            letter-spacing:
                1px;

            color:
                #766875;
        }


        /* ==================================================
           REVEAL BOX
        ================================================== */

        .love-reveal-box {

            position:
                relative;

            width:
                100%;

            min-height:
                235px;

            display:
                flex;

            flex-direction:
                column;

            align-items:
                center;

            justify-content:
                center;

            overflow:
                hidden;

            border:
                1px solid
                rgba(218,185,119,0.13);

            border-radius:
                23px;

            background:

                radial-gradient(
                    circle at center,
                    rgba(218,185,119,0.07),
                    transparent 63%
                ),

                rgba(255,255,255,0.025);

            box-shadow:

                inset
                0 0 40px
                rgba(218,185,119,0.025),

                0 20px 60px
                rgba(0,0,0,0.22);

            animation:
                revealBoxFloat
                4s
                ease-in-out
                infinite;
        }


        .love-reveal-box.flash {

            animation:
                revealFlash
                .55s
                cubic-bezier(.22,1,.36,1);
        }


        .love-reveal-ring {

            position:
                absolute;

            border-radius:
                50%;

            pointer-events:
                none;
        }


        .ring-one {

            width:
                180px;

            height:
                180px;

            border:
                1px solid
                rgba(218,185,119,0.07);

            animation:
                loveRingSpin
                9s
                linear
                infinite;
        }


        .ring-two {

            width:
                250px;

            height:
                250px;

            border:
                1px dashed
                rgba(190,130,150,0.05);

            animation:
                loveRingSpinReverse
                12s
                linear
                infinite;
        }


        .love-reveal-icon {

            position:
                relative;

            z-index:
                3;

            width:
                68px;

            height:
                68px;

            display:
                flex;

            align-items:
                center;

            justify-content:
                center;

            border-radius:
                50%;

            background:
                rgba(218,185,119,0.06);

            border:
                1px solid
                rgba(218,185,119,0.15);

            color:
                #dfc58d;

            font-size:
                27px;

            margin-bottom:
                17px;

            animation:
                revealIconPulse
                2.2s
                ease-in-out
                infinite;
        }


        .love-reveal-text {

            position:
                relative;

            z-index:
                3;

            min-height:
                52px;

            padding:
                0
                15px;

            display:
                flex;

            align-items:
                center;

            justify-content:
                center;

            color:
                #f5ede2;

            font-family:
                "Cormorant Garamond",
                Georgia,
                serif;

            font-size:
                clamp(
                    29px,
                    8vw,
                    43px
                );

            line-height:
                1;

            font-weight:
                600;

            text-shadow:
                0 0 20px
                rgba(218,185,119,0.08);

            transition:
                opacity
                .35s
                ease,

                transform
                .35s
                ease;
        }


        /* ==================================================
           HINT
        ================================================== */

        .love-game-hint {

            min-height:
                62px;

            margin-top:
                17px;

            color:
                #b9a9af;

            font-size:
                12px;

            line-height:
                1.8;
        }


        /* ==================================================
           BUTTON
        ================================================== */

        .love-click-button,
        .love-game-next {

            width:
                100%;

            min-height:
                58px;

            border-radius:
                15px;

            color:
                #f6eee3;

            font-size:
                10px;

            letter-spacing:
                2px;

            transition:

                transform
                .2s
                ease,

                background
                .3s
                ease,

                box-shadow
                .3s
                ease,

                opacity
                .6s
                ease;
        }


        .love-click-button {

            margin-top:
                15px;

            border:
                1px solid
                rgba(218,185,119,0.22);

            background:

                linear-gradient(
                    135deg,
                    rgba(190,105,139,0.14),
                    rgba(218,185,119,0.08)
                );
        }


        .love-click-button.finished {

            opacity:
                .42;

            pointer-events:
                none;
        }


        .love-game-complete {

            margin-top:
                16px;

            font-family:
                "Cormorant Garamond",
                Georgia,
                serif;

            font-size:
                24px;

            line-height:
                1;

            color:
                #dabe86;

            opacity:
                0;

            transform:
                translateY(10px);

            transition:

                opacity
                .8s
                ease,

                transform
                .8s
                ease;
        }


        .love-game-complete.show {

            opacity:
                1;

            transform:
                translateY(0);
        }


        .love-game-complete span {

            font-family:
                "DM Sans",
                Arial,
                sans-serif;

            font-size:
                10px;

            color:
                #ae9aa2;

            letter-spacing:
                .5px;
        }


        .love-game-next {

            margin-top:
                13px;

            border:
                1px solid
                rgba(218,185,119,0.18);

            background:
                rgba(255,255,255,0.035);

            opacity:
                0;

            pointer-events:
                none;

            transform:
                translateY(10px);
        }


        .love-game-next.show {

            opacity:
                1;

            pointer-events:
                auto;

            transform:
                translateY(0);
        }


        .love-click-button:active,
        .love-game-next:active {

            transform:
                scale(.97);
        }


        /* ==================================================
           PARTICLES
        ================================================== */

        .love-game-particle {

            position:
                fixed;

            z-index:
                200;

            pointer-events:
                none;

            font-size:
                16px;

            animation:
                loveParticle
                1.15s
                ease-out
                forwards;
        }


        /* ==================================================
           BACKGROUND
        ================================================== */

        .love-game-orb {

            position:
                absolute;

            border-radius:
                50%;

            filter:
                blur(65px);

            pointer-events:
                none;
        }


        .love-orb-one {

            width:
                250px;

            height:
                250px;

            left:
                -95px;

            top:
                9%;

            background:
                rgba(189,94,125,0.09);

            animation:
                loveOrbOne
                8s
                ease-in-out
                infinite;
        }


        .love-orb-two {

            width:
                280px;

            height:
                280px;

            right:
                -105px;

            bottom:
                3%;

            background:
                rgba(218,185,119,0.07);

            animation:
                loveOrbTwo
                9s
                ease-in-out
                infinite;
        }


        .love-game-stars {

            position:
                absolute;

            inset:
                0;

            pointer-events:
                none;
        }


        .love-game-stars span {

            position:
                absolute;

            color:
                rgba(228,207,165,0.62);

            opacity:
                0;

            animation:
                loveGameStar
                4s
                ease-in-out
                infinite;
        }


        .love-game-stars span:nth-child(1) {

            left:
                8%;

            top:
                13%;
        }


        .love-game-stars span:nth-child(2) {

            right:
                10%;

            top:
                19%;

            animation-delay:
                1s;
        }


        .love-game-stars span:nth-child(3) {

            left:
                13%;

            bottom:
                20%;

            animation-delay:
                2s;
        }


        .love-game-stars span:nth-child(4) {

            right:
                12%;

            bottom:
                17%;

            animation-delay:
                1.4s;
        }


        .love-game-stars span:nth-child(5) {

            left:
                48%;

            top:
                8%;

            animation-delay:
                2.5s;
        }


        .love-game-stars span:nth-child(6) {

            right:
                34%;

            bottom:
                9%;

            animation-delay:
                3s;
        }


        .love-game-stars span:nth-child(7) {

            left:
                25%;

            top:
                29%;

            animation-delay:
                1.7s;
        }


        /* ==================================================
           ANIMATIONS
        ================================================== */

        @keyframes loveGameEntrance {

            from {

                opacity:
                    0;

                transform:
                    translateY(30px)
                    scale(.95);
            }

            to {

                opacity:
                    1;

                transform:
                    translateY(0)
                    scale(1);
            }
        }


        @keyframes revealBoxFloat {

            0%,
            100% {

                transform:
                    translateY(0);
            }

            50% {

                transform:
                    translateY(-5px);
            }
        }


        @keyframes revealFlash {

            0% {

                transform:
                    scale(1);
            }

            35% {

                transform:
                    scale(.95)
                    rotate(-1deg);
            }

            70% {

                transform:
                    scale(1.04)
                    rotate(1deg);
            }

            100% {

                transform:
                    scale(1)
                    rotate(0);
            }
        }


        @keyframes revealIconPulse {

            0%,
            100% {

                transform:
                    scale(1);
            }

            50% {

                transform:
                    scale(1.1);
            }
        }


        @keyframes loveRingSpin {

            from {

                transform:
                    rotate(0deg);
            }

            to {

                transform:
                    rotate(360deg);
            }
        }


        @keyframes loveRingSpinReverse {

            from {

                transform:
                    rotate(360deg);
            }

            to {

                transform:
                    rotate(0deg);
            }
        }


        @keyframes loveParticle {

            0% {

                opacity:
                    1;

                transform:
                    translate(0,0)
                    scale(.5)
                    rotate(0deg);
            }

            100% {

                opacity:
                    0;

                transform:
                    translate(
                        var(--lx),
                        var(--ly)
                    )
                    scale(1.5)
                    rotate(var(--lr));
            }
        }


        @keyframes loveOrbOne {

            0%,
            100% {

                transform:
                    translate(0,0)
                    scale(1);
            }

            50% {

                transform:
                    translate(40px,25px)
                    scale(1.18);
            }
        }


        @keyframes loveOrbTwo {

            0%,
            100% {

                transform:
                    translate(0,0)
                    scale(1);
            }

            50% {

                transform:
                    translate(-35px,-30px)
                    scale(1.16);
            }
        }


        @keyframes loveGameStar {

            0%,
            100% {

                opacity:
                    0;

                transform:
                    scale(.5)
                    rotate(0deg);
            }

            35% {

                opacity:
                    1;
            }

            60% {

                opacity:
                    .25;

                transform:
                    scale(1.25)
                    rotate(90deg);
            }

            80% {

                opacity:
                    .8;
            }
        }


        /* ==================================================
           MOBILE
        ================================================== */

        @media (max-width: 390px) {

            .love-game-card {

                padding:
                    24px
                    14px
                    27px;
            }


            .love-reveal-box {

                min-height:
                    215px;
            }


            .love-reveal-text {

                font-size:
                    27px;
            }


            .love-game-hint {

                font-size:
                    11px;
            }
        }


        @media (min-width: 700px) {

            .love-click-button:hover,
            .love-game-next:hover {

                background:

                    linear-gradient(
                        135deg,
                        rgba(190,105,139,0.22),
                        rgba(218,185,119,0.15)
                    );

                box-shadow:
                    0 0 30px
                    rgba(218,185,119,0.05);
            }
        }

    </style>


    <script>

        const anniversaryPage3 =
            document.getElementById(
                "anniversaryPage3"
            );


        const loveClickNumber =
            document.getElementById(
                "loveClickNumber"
            );


        const loveRevealBox =
            document.getElementById(
                "loveRevealBox"
            );


        const loveRevealIcon =
            document.getElementById(
                "loveRevealIcon"
            );


        const loveRevealText =
            document.getElementById(
                "loveRevealText"
            );


        const loveGameHint =
            document.getElementById(
                "loveGameHint"
            );


        const loveClickButton =
            document.getElementById(
                "loveClickButton"
            );


        const loveGameComplete =
            document.getElementById(
                "loveGameComplete"
            );


        const loveGameNext =
            document.getElementById(
                "loveGameNext"
            );


        /*
            EXACTLY 10 CLICKS
        */

        const loveWords = [

            {
                text:
                    "Meri Jaan ❤️",

                icon:
                    "❤️"
            },


            {
                text:
                    "Mera Bachha 🥹",

                icon:
                    "🫶🏻"
            },


            {
                text:
                    "My Love 🤍",

                icon:
                    "🤍"
            },


            {
                text:
                    "My Life ✨",

                icon:
                    "✨"
            },


            {
                text:
                    "Meri Duniya 🌙",

                icon:
                    "🌙"
            },


            {
                text:
                    "Meri Sadaf 💍",

                icon:
                    "💍"
            },


            {
                text:
                    "Mera Sukoon 🫶🏻",

                icon:
                    "🕊️"
            },


            {
                text:
                    "Meri Pagali 😂❤️",

                icon:
                    "😂"
            },


            {
                text:
                    "Meri Begam 👑",

                icon:
                    "👑"
            },


            {
                text:
                    "Meri Hamesha ❤️",

                icon:
                    "∞"
            }

        ];


        let loveClickIndex =
            0;


        /*
            PAGE 2 → PAGE 3
        */

        gratitudeNext.addEventListener(
            "click",
            function () {

                anniversaryPage2.style.transition =
                    "opacity .9s ease, transform .9s ease";


                anniversaryPage2.style.opacity =
                    "0";


                anniversaryPage2.style.transform =
                    "scale(.97)";


                setTimeout(
                    function () {

                        anniversaryPage2.style.visibility =
                            "hidden";


                        anniversaryPage2.style.pointerEvents =
                            "none";


                        anniversaryPage3.classList.add(
                            "active"
                        );


                        anniversaryPage3.scrollTop =
                            0;

                    },
                    900
                );

            }
        );


        /*
            PARTICLES
        */

        function createLoveParticles() {

            const symbols = [

                "🤍",
                "❤️",
                "✨",
                "♡",
                "✦",
                "💗",
                "🥹"

            ];


            const rect =
                loveRevealBox
                    .getBoundingClientRect();


            const centerX =
                rect.left +
                rect.width / 2;


            const centerY =
                rect.top +
                rect.height / 2;


            for (
                let i = 0;
                i < 18;
                i++
            ) {

                const particle =
                    document.createElement(
                        "div"
                    );


                particle.className =
                    "love-game-particle";


                particle.textContent =
                    symbols[
                        Math.floor(
                            Math.random()
                            *
                            symbols.length
                        )
                    ];


                particle.style.left =
                    centerX
                    +
                    "px";


                particle.style.top =
                    centerY
                    +
                    "px";


                particle.style.setProperty(
                    "--lx",
                    (
                        (Math.random() - .5)
                        * 210
                    )
                    +
                    "px"
                );


                particle.style.setProperty(
                    "--ly",
                    (
                        (Math.random() - .5)
                        * 190
                    )
                    +
                    "px"
                );


                particle.style.setProperty(
                    "--lr",
                    (
                        (Math.random() - .5)
                        * 150
                    )
                    +
                    "deg"
                );


                document.body.appendChild(
                    particle
                );


                setTimeout(
                    function () {

                        particle.remove();

                    },
                    1200
                );
            }
        }


        /*
            BUTTON CLICK
        */

        loveClickButton.addEventListener(
            "click",
            function () {

                if (
                    loveClickIndex >=
                    10
                ) {

                    return;
                }


                loveRevealBox.classList.remove(
                    "flash"
                );


                void
                    loveRevealBox.offsetWidth;


                loveRevealBox.classList.add(
                    "flash"
                );


                createLoveParticles();


                const currentWord =
                    loveWords[
                        loveClickIndex
                    ];


                loveRevealText.style.opacity =
                    "0";


                loveRevealText.style.transform =
                    "translateY(8px)";


                setTimeout(
                    function () {

                        loveRevealText.textContent =
                            currentWord.text;


                        loveRevealIcon.textContent =
                            currentWord.icon;


                        loveRevealText.style.transition =
                            "opacity .4s ease, transform .4s ease";


                        loveRevealText.style.opacity =
                            "1";


                        loveRevealText.style.transform =
                            "translateY(0)";

                    },
                    150
                );


                loveClickIndex++;


                loveClickNumber.textContent =
                    String(
                        loveClickIndex
                    )
                    .padStart(
                        2,
                        "0"
                    );


                if (
                    loveClickIndex <
                    10
                ) {

                    loveGameHint.innerHTML =

                        (
                            10 -
                            loveClickIndex
                        )
                        +
                        " aur little surprises baqi hain... 🥹🤍"
                        +
                        "<br>"
                        +
                        "Keep tapping, Sadaf. ❤️";

                }


                /*
                    10TH CLICK
                */

                if (
                    loveClickIndex ===
                    10
                ) {

                    loveClickButton.textContent =
                        "10 / 10 — MERI HAMESHA ❤️";


                    loveClickButton.classList.add(
                        "finished"
                    );


                    loveGameHint.innerHTML =

                        "Har naam ke peeche ek hi feeling thi..."
                        +
                        "<br>"
                        +
                        "<span style='color:#d8bb83;'>"
                        +
                        "I choose you. Every time. 🤍"
                        +
                        "</span>";


                    setTimeout(
                        function () {

                            loveGameComplete.classList.add(
                                "show"
                            );

                        },
                        500
                    );


                    setTimeout(
                        function () {

                            loveGameNext.classList.add(
                                "show"
                            );

                        },
                        1200
                    );
                }

            }
        );


        /*
            NEXT
            Actual Page 4 will be added
            in the next part.
        */

        loveGameNext.addEventListener(
            "click",
            function () {

                anniversaryPage3.style.transition =
                    "opacity .9s ease, transform .9s ease";


                anniversaryPage3.style.opacity =
                    "0";


                anniversaryPage3.style.transform =
                    "scale(1.03)";


                setTimeout(
                    function () {

                        anniversaryPage3.style.visibility =
                            "hidden";


                        anniversaryPage3.style.pointerEvents =
                            "none";

                    },
                    900
                );

            }
        );

    </script>
        <!-- ==================================================
         PAGE 4 : OUR FUTURE
    ================================================== -->

    <section
        class="anniversary-page future-page"
        id="anniversaryPage4"
    >

        <div class="future-orb future-orb-one"></div>
        <div class="future-orb future-orb-two"></div>


        <div class="future-stars">

            <span>✦</span>
            <span>✧</span>
            <span>♡</span>
            <span>✦</span>
            <span>🤍</span>
            <span>✧</span>

        </div>


        <div class="future-card">

            <div class="future-label">
                CHAPTER FOUR • TOMORROW
            </div>


            <div class="future-symbol">
                ∞
            </div>


            <h2>
                Our Future,
                <span>Together</span> 🌙
            </h2>


            <div class="future-divider"></div>


            <p class="future-text">

When I think about my future, I always hope to see you in it. 🤍✨

I don't dream of a perfect life — I dream of a beautiful life. A life where we grow together, learn together, support each other, and keep choosing each other through every season of life. 🌙❤️

I imagine countless ordinary days becoming special simply because you are there. 🫶🏻 Maybe some days will be quiet, some will be crazy, some will be full of laughter 😂, and some will be difficult... but I still want you beside me through all of them. 🤍

I want us to achieve our goals together. 🎯✨ I want to see you succeed, celebrate your happiness, stand beside you when things are difficult, and remind you how capable and beautiful you are whenever you forget. 🥹❤️

I want us to create countless happy memories. 📸💗 Not only huge moments, but all the tiny things too — random conversations, late-night talks, silly jokes, unexpected smiles, little fights that end in laughter, and those peaceful moments where we don't even need to say anything. 🌷

When I imagine the future, I don't imagine perfection. I imagine two people who keep learning how to understand each other better. Two people who keep respecting each other. Two people who keep saying, “I'm here,” even when life gets complicated. 🤝🏻❤️

No matter what challenges life brings, I hope we always stay by each other's side. 🫶🏻

There may be days when things don't go according to plan. There may be misunderstandings, stress, distance, responsibilities and moments that test us. But even then, I hope we remember how beautifully our journey began. 🥹🌙

I hope we never become strangers to each other.

I hope we never stop talking.

I hope we never stop listening.

I hope we never stop caring.

And most importantly, I hope we never stop choosing each other. ❤️

Because when I think about tomorrow, I don't just see a future...

I see you in it. 🤍

I see more memories waiting to be created. 📖✨

More places to discover. 🌎

More dreams to chase. 🎯

More reasons to laugh. 😂💗

More moments where I can look at you and quietly think...

“I'm really lucky that this person is part of my life.” 🥹❤️

And if life gives us a thousand different roads, I hope somehow, every road still leads us back to each other. 🌙🤍

I don't know exactly what the future will look like.

But one thing I know...

I want it to have you in it. ❤️

            </p>


            <div class="future-quote">

                “I don't need a perfect future...
                <br>
                I just want a future where
                <span>you're there.</span> 🤍”

            </div>


            <!-- ==============================
                 MINI FUTURE GAME
            ============================== -->

            <div class="future-game">

                <div class="future-game-title">
                    UNLOCK OUR FUTURE ✨
                </div>

                <p>
                    Tap each little dream
                    and unlock what I want
                    with you. 🥹❤️
                </p>


                <div
                    class="future-dream-grid"
                    id="futureDreamGrid"
                >

                    <button
                        class="future-dream"
                        data-dream="0"
                    >

                        <span>
                            🏡
                        </span>

                        <small>
                            DREAM 01
                        </small>

                    </button>


                    <button
                        class="future-dream"
                        data-dream="1"
                    >

                        <span>
                            🌎
                        </span>

                        <small>
                            DREAM 02
                        </small>

                    </button>


                    <button
                        class="future-dream"
                        data-dream="2"
                    >

                        <span>
                            📸
                        </span>

                        <small>
                            DREAM 03
                        </small>

                    </button>


                    <button
                        class="future-dream"
                        data-dream="3"
                    >

                        <span>
                            ♾️
                        </span>

                        <small>
                            DREAM 04
                        </small>

                    </button>

                </div>


                <div
                    class="future-dream-result"
                    id="futureDreamResult"
                >
                    Choose a dream... 🤍
                </div>


                <button
                    class="future-next"
                    id="futureNext"
                >
                    CONTINUE OUR JOURNEY ✦
                </button>

            </div>

        </div>

    </section>


    <style>

        /* ==================================================
           PAGE
        ================================================== */

        .future-page {

            opacity:
                0;

            visibility:
                hidden;

            pointer-events:
                none;

            background:

                radial-gradient(
                    circle at 50% 18%,
                    rgba(218,185,119,0.10),
                    transparent 30%
                ),

                radial-gradient(
                    circle at 12% 82%,
                    rgba(189,94,125,0.10),
                    transparent 31%
                ),

                #0b1224;

            transition:

                opacity
                1s
                ease,

                visibility
                1s
                ease;
        }


        .future-page.active {

            opacity:
                1;

            visibility:
                visible;

            pointer-events:
                auto;
        }


        .future-card {

            position:
                relative;

            z-index:
                5;

            width:
                100%;

            max-width:
                500px;

            margin:
                auto;

            padding:
                30px
                18px
                34px;

            border:
                1px solid
                rgba(223,190,125,0.15);

            border-radius:
                28px;

            background:

                linear-gradient(
                    145deg,
                    rgba(255,255,255,0.055),
                    rgba(255,255,255,0.018)
                );

            backdrop-filter:
                blur(16px);

            -webkit-backdrop-filter:
                blur(16px);

            box-shadow:

                0 30px 95px
                rgba(0,0,0,0.44);

            text-align:
                center;

            animation:
                futureCardEntrance
                1.1s
                cubic-bezier(.22,1,.36,1);
        }


        .future-label {

            font-size:
                9px;

            letter-spacing:
                3px;

            color:
                #d5b77e;

            margin-bottom:
                16px;
        }


        .future-symbol {

            width:
                70px;

            height:
                70px;

            margin:
                0
                auto
                17px;

            display:
                flex;

            align-items:
                center;

            justify-content:
                center;

            border-radius:
                50%;

            border:
                1px solid
                rgba(218,185,119,0.17);

            color:
                #dfc48d;

            background:
                rgba(218,185,119,0.045);

            font-family:
                "Cormorant Garamond",
                Georgia,
                serif;

            font-size:
                33px;

            animation:
                futureSymbol
                3s
                ease-in-out
                infinite;
        }


        .future-card h2 {

            font-family:
                "Cormorant Garamond",
                Georgia,
                serif;

            font-size:
                clamp(
                    34px,
                    10vw,
                    52px
                );

            font-weight:
                500;

            line-height:
                1;

            color:
                #f8f0e2;
        }


        .future-card h2 span {

            color:
                #d5a36e;

            font-style:
                italic;
        }


        .future-divider {

            width:
                48px;

            height:
                1px;

            margin:
                20px
                auto
                23px;

            background:

                linear-gradient(
                    90deg,
                    transparent,
                    #d5b978,
                    transparent
                );
        }


        .future-text {

            text-align:
                left;

            color:
                #d5c9ce;

            font-size:
                13px;

            line-height:
                2;

            white-space:
                pre-line;
        }


        .future-quote {

            margin-top:
                26px;

            padding:
                20px
                15px;

            border-top:
                1px solid
                rgba(255,255,255,0.06);

            border-bottom:
                1px solid
                rgba(255,255,255,0.06);

            font-family:
                "Cormorant Garamond",
                Georgia,
                serif;

            font-size:
                21px;

            line-height:
                1.35;

            color:
                #c8b2b9;
        }


        .future-quote span {

            color:
                #e0bd7e;
        }


        /* ==================================================
           FUTURE GAME
        ================================================== */

        .future-game {

            margin-top:
                28px;

            padding:
                21px
                15px
                18px;

            border:
                1px solid
                rgba(218,185,119,0.10);

            border-radius:
                21px;

            background:
                rgba(255,255,255,0.025);
        }


        .future-game-title {

            font-size:
                9px;

            letter-spacing:
                3px;

            color:
                #d6b87b;
        }


        .future-game > p {

            margin-top:
                10px;

            color:
                #aa999f;

            font-size:
                11px;

            line-height:
                1.7;
        }


        .future-dream-grid {

            display:
                grid;

            grid-template-columns:
                repeat(2, 1fr);

            gap:
                9px;

            margin-top:
                18px;
        }


        .future-dream {

            min-height:
                92px;

            border:
                1px solid
                rgba(218,185,119,0.10);

            border-radius:
                16px;

            background:
                rgba(255,255,255,0.025);

            color:
                #eee4d8;

            display:
                flex;

            flex-direction:
                column;

            align-items:
                center;

            justify-content:
                center;

            gap:
                7px;

            transition:
                transform
                .25s
                ease,

                background
                .3s
                ease,

                border-color
                .3s
                ease;
        }


        .future-dream span {

            font-size:
                26px;
        }


        .future-dream small {

            font-size:
                8px;

            letter-spacing:
                1.5px;

            color:
                #82747b;
        }


        .future-dream.opened {

            border-color:
                rgba(218,185,119,0.28);

            background:
                rgba(218,185,119,0.07);

            transform:
                translateY(-2px);
        }


        .future-dream-result {

            min-height:
                80px;

            margin-top:
                15px;

            display:
                flex;

            align-items:
                center;

            justify-content:
                center;

            padding:
                10px;

            border:
                1px solid
                rgba(255,255,255,0.05);

            border-radius:
                14px;

            color:
                #c7b7bd;

            font-size:
                11px;

            line-height:
                1.8;

            white-space:
                pre-line;
        }


        .future-next {

            width:
                100%;

            min-height:
                56px;

            margin-top:
                13px;

            border:
                1px solid
                rgba(218,185,119,0.19);

            border-radius:
                14px;

            background:
                linear-gradient(
                    135deg,
                    rgba(190,105,139,0.13),
                    rgba(218,185,119,0.08)
                );

            color:
                #f4ebdf;

            font-size:
                10px;

            letter-spacing:
                1.7px;

            opacity:
                0;

            pointer-events:
                none;

            transform:
                translateY(10px);

            transition:
                opacity
                .7s
                ease,

                transform
                .7s
                ease;
        }


        .future-next.show {

            opacity:
                1;

            pointer-events:
                auto;

            transform:
                translateY(0);
        }


        .future-dream:active,
        .future-next:active {

            transform:
                scale(.97);
        }


        /* ==================================================
           BACKGROUND
        ================================================== */

        .future-orb {

            position:
                absolute;

            border-radius:
                50%;

            filter:
                blur(65px);

            pointer-events:
                none;
        }


        .future-orb-one {

            width:
                250px;

            height:
                250px;

            left:
                -95px;

            top:
                9%;

            background:
                rgba(189,94,125,0.09);

            animation:
                futureOrbOne
                8s
                ease-in-out
                infinite;
        }


        .future-orb-two {

            width:
                280px;

            height:
                280px;

            right:
                -110px;

            bottom:
                3%;

            background:
                rgba(218,185,119,0.07);

            animation:
                futureOrbTwo
                9s
                ease-in-out
                infinite;
        }


        .future-stars {

            position:
                absolute;

            inset:
                0;

            pointer-events:
                none;
        }


        .future-stars span {

            position:
                absolute;

            color:
                rgba(229,208,166,0.60);

            opacity:
                0;

            animation:
                futureStar
                4s
                ease-in-out
                infinite;
        }


        .future-stars span:nth-child(1) {

            left:
                8%;

            top:
                13%;
        }


        .future-stars span:nth-child(2) {

            right:
                11%;

            top:
                18%;

            animation-delay:
                1s;
        }


        .future-stars span:nth-child(3) {

            left:
                13%;

            bottom:
                20%;

            animation-delay:
                2s;
        }


        .future-stars span:nth-child(4) {

            right:
                12%;

            bottom:
                17%;

            animation-delay:
                1.4s;
        }


        .future-stars span:nth-child(5) {

            left:
                48%;

            top:
                8%;

            animation-delay:
                2.5s;
        }


        .future-stars span:nth-child(6) {

            right:
                34%;

            bottom:
                9%;

            animation-delay:
                3s;
        }


        /* ==================================================
           ANIMATIONS
        ================================================== */

        @keyframes futureCardEntrance {

            from {

                opacity:
                    0;

                transform:
                    translateY(30px)
                    scale(.95);
            }

            to {

                opacity:
                    1;

                transform:
                    translateY(0)
                    scale(1);
            }
        }


        @keyframes futureSymbol {

            0%,
            100% {

                transform:
                    scale(1);
            }

            50% {

                transform:
                    scale(1.08);
            }
        }


        @keyframes futureOrbOne {

            0%,
            100% {

                transform:
                    translate(0,0)
                    scale(1);
            }

            50% {

                transform:
                    translate(40px,25px)
                    scale(1.18);
            }
        }


        @keyframes futureOrbTwo {

            0%,
            100% {

                transform:
                    translate(0,0)
                    scale(1);
            }

            50% {

                transform:
                    translate(-35px,-30px)
                    scale(1.16);
            }
        }


        @keyframes futureStar {

            0%,
            100% {

                opacity:
                    0;

                transform:
                    scale(.5)
                    rotate(0deg);
            }

            35% {

                opacity:
                    1;
            }

            60% {

                opacity:
                    .25;

                transform:
                    scale(1.25)
                    rotate(90deg);
            }

            80% {

                opacity:
                    .8;
            }
        }


        /* ==================================================
           MOBILE
        ================================================== */

        @media (max-width: 390px) {

            .future-card {

                padding:
                    25px
                    14px
                    28px;
            }


            .future-text {

                font-size:
                    12px;

                line-height:
                    1.9;
            }


            .future-quote {

                font-size:
                    19px;
            }


            .future-game {

                padding:
                    19px
                    12px
                    16px;
            }
        }


        @media (min-width: 700px) {

            .future-card {

                padding:
                    42px
                    30px
                    38px;
            }


            .future-text {

                font-size:
                    14px;
            }


            .future-dream:hover {

                transform:
                    translateY(-4px);

                border-color:
                    rgba(218,185,119,0.24);

                background:
                    rgba(218,185,119,0.06);
            }


            .future-next:hover {

                background:
                    linear-gradient(
                        135deg,
                        rgba(190,105,139,0.22),
                        rgba(218,185,119,0.15)
                    );
            }
        }

    </style>


    <script>

        const anniversaryPage4 =
            document.getElementById(
                "anniversaryPage4"
            );


        const futureDreams =
            document.querySelectorAll(
                ".future-dream"
            );


        const futureDreamResult =
            document.getElementById(
                "futureDreamResult"
            );


        const futureNext =
            document.getElementById(
                "futureNext"
            );


        const futureDreamTexts = [

            `DREAM 01 🏡❤️

Ek peaceful life...
jahan hum dono apni choti si duniya banayein.

Aisi jagah jahan sukoon ho,
laughter ho,
aur har normal day bhi special lage
sirf isliye kyunki hum saath hain. 🤍`,

            `DREAM 02 🌎✨

Duniya ko saath explore karna.

Nayi jagahen,
nayi memories,
random adventures,
aur bohat sari pictures
jo baad mein dekh kar hum dono hans sakein. 📸😂❤️`,

            `DREAM 03 📖💗

Countless memories.

Choti choti moments,
special dates,
random conversations,
unexpected happiness,
aur aise hazaron moments
jinhein hum ek din
mil kar yaad karein. 🥹`,

            `DREAM 04 ♾️🤍

Sabse simple dream...

Life chahe jitni change ho,
hum ek dusre ko choose karte rahein.

Understand.
Respect.
Support.
Love.

Again and again.
Always. ❤️`

        ];


        let openedFutureDreams =
            0;


        /*
            PAGE 3 → PAGE 4
        */

        loveGameNext.addEventListener(
            "click",
            function () {

                anniversaryPage3.style.transition =
                    "opacity .9s ease, transform .9s ease";


                anniversaryPage3.style.opacity =
                    "0";


                anniversaryPage3.style.transform =
                    "scale(.97)";


                setTimeout(
                    function () {

                        anniversaryPage3.style.visibility =
                            "hidden";


                        anniversaryPage3.style.pointerEvents =
                            "none";


                        anniversaryPage4.classList.add(
                            "active"
                        );


                        anniversaryPage4.scrollTop =
                            0;

                    },
                    900
                );

            }
        );


        /*
            FUTURE DREAM GAME
        */

        futureDreams.forEach(
            function (
                dream,
                index
            ) {

                dream.addEventListener(
                    "click",
                    function () {

                        if (
                            dream.classList.contains(
                                "opened"
                            )
                        ) {

                            return;

                        }


                        dream.classList.add(
                            "opened"
                        );


                        openedFutureDreams++;


                        futureDreamResult.textContent =
                            futureDreamTexts[
                                index
                            ];


                        dream.querySelector(
                            "small"
                        ).textContent =
                            "UNLOCKED 🤍";


                        if (
                            openedFutureDreams === 4
                        ) {

                            futureDreamResult.textContent =

                                "All four dreams unlocked. 🥹❤️\n\nAnd honestly, my biggest dream is simple...\nA future where I still get to call you mine. 🤍∞";


                            futureNext.classList.add(
                                "show"
                            );

                        }

                    }
                );

            }
        );


        /*
            NEXT CHAPTER
            Page 5 will be added next.
        */

        futureNext.addEventListener(
            "click",
            function () {

                anniversaryPage4.style.transition =
                    "opacity .9s ease, transform .9s ease";


                anniversaryPage4.style.opacity =
                    "0";


                anniversaryPage4.style.transform =
                    "scale(1.03)";


                setTimeout(
                    function () {

                        anniversaryPage4.style.visibility =
                            "hidden";


                        anniversaryPage4.style.pointerEvents =
                            "none";

                    },
                    900
                );

            }
        );

    </script>
        <!-- ==================================================
         PAGE 5 : OUR MEMORIES
    ================================================== -->

    <section
        class="anniversary-page memories-page"
        id="anniversaryPage5"
    >

        <div class="memories-orb memories-orb-one"></div>
        <div class="memories-orb memories-orb-two"></div>


        <div class="memories-stars">

            <span>✦</span>
            <span>♡</span>
            <span>✧</span>
            <span>🤍</span>
            <span>✦</span>
            <span>♡</span>

        </div>


        <div class="memories-card">

            <div class="memories-label">
                CHAPTER FIVE • OUR MEMORIES
            </div>


            <div class="memories-symbol">
                ♡
            </div>


            <h2>
                Every Moment
                <span>With You</span> 🤍
            </h2>


            <div class="memories-divider"></div>


            <p class="memories-text">

Every moment and every day we have spent together is special to me and holds a beautiful place in my heart. 🤍✨

Our memories will always be among the most precious parts of my life. 📖❤️ Every little moment, every conversation, every laugh, every silly बात, every peaceful silence, and every time we simply had each other... all of it means more to me than I can explain. 🥹

Sometimes I think about how quickly time passes when I'm with you. ⏳💗 A whole day can feel like a few minutes, because when I'm with you, I never really want the moment to end.

I want to spend a beautiful and peaceful life with you. 🌙🤍 A life where we stand beside each other, holding each other's hands through every phase of life. 🫶🏻

I know life won't always be perfect. Difficulties may come. There may be stressful days, misunderstandings, responsibilities, unexpected problems and moments when things feel heavy. 🌧️

But I believe our love, trust, patience and support for each other can give us the strength to face them together. 🤝🏻❤️

I don't want us to run away from difficult days. I want us to face them together, learn from them together, and come out even stronger. 🥹💗

When one of us feels weak, I want the other one to become their strength.

When one of us is tired, I want the other to say,
“I'm here.” 🤍

When one of us succeeds, I want both of us to celebrate. 🎉✨

And when something goes wrong, I want us to remember that we are on the same side. ❤️

Together, we will overcome every challenge. 🌙

Together, we will make memories that we will one day look back at and smile about. 📸🥹

And with Allah's help and blessings, I pray that our journey always remains beautiful, peaceful, strong and full of love. 🤲🏻🤍

I pray that every year we look back and realise that we didn't just spend another year together...

we built another year of memories together. ❤️‍🩹

I want more ordinary days with you.

More random conversations.

More laughter.

More “where are you?” messages. 😂

More moments where we don't even know what we're talking about but still don't want the conversation to end. 🥹

More memories.

More smiles.

More peace.

More love.

And most importantly...

More us. 🤍♾️

Because at the end of everything, the memories we create together will be the little pieces of our story that stay with us forever. ❤️

            </p>


            <div class="memories-quote">

                “The best memories
                <br>
                are the ones
                <span>
                    we make together. 🤍
                </span>”

            </div>


            <!-- ==================================================
                 MEMORY GAME
            ================================================== -->

            <div class="memory-game">

                <div class="memory-game-label">
                    UNLOCK FIVE MOMENTS ✨
                </div>

                <p>
                    Tap each memory and unlock
                    a little piece of our story. 🥹❤️
                </p>


                <div
                    class="memory-game-grid"
                    id="memoryGameGrid"
                >

                    <button
                        class="memory-game-item"
                        data-memory="0"
                    >

                        <span>
                            🌙
                        </span>

                        <small>
                            MOMENT 01
                        </small>

                    </button>


                    <button
                        class="memory-game-item"
                        data-memory="1"
                    >

                        <span>
                            💬
                        </span>

                        <small>
                            MOMENT 02
                        </small>

                    </button>


                    <button
                        class="memory-game-item"
                        data-memory="2"
                    >

                        <span>
                            😂
                        </span>

                        <small>
                            MOMENT 03
                        </small>

                    </button>


                    <button
                        class="memory-game-item"
                        data-memory="3"
                    >

                        <span>
                            🫶🏻
                        </span>

                        <small>
                            MOMENT 04
                        </small>

                    </button>


                    <button
                        class="memory-game-item"
                        data-memory="4"
                    >

                        <span>
                            ❤️
                        </span>

                        <small>
                            MOMENT 05
                        </small>

                    </button>

                </div>


                <div
                    class="memory-game-result"
                    id="memoryGameResult"
                >

                    Choose a memory... 🤍

                </div>


                <div
                    class="memory-progress-text"
                    id="memoryProgressText"
                >

                    0 / 5 UNLOCKED

                </div>


                <button
                    class="memories-next"
                    id="memoriesNext"
                >

                    CONTINUE →
                    🤍

                </button>

            </div>

        </div>

    </section>


    <style>

        /* ==================================================
           PAGE
        ================================================== */

        .memories-page {

            opacity:
                0;

            visibility:
                hidden;

            pointer-events:
                none;

            background:

                radial-gradient(
                    circle at 50% 18%,
                    rgba(218,185,119,0.10),
                    transparent 29%
                ),

                radial-gradient(
                    circle at 12% 82%,
                    rgba(189,94,125,0.10),
                    transparent 30%
                ),

                #0b1224;

            transition:

                opacity
                1s
                ease,

                visibility
                1s
                ease;
        }


        .memories-page.active {

            opacity:
                1;

            visibility:
                visible;

            pointer-events:
                auto;
        }


        .memories-card {

            position:
                relative;

            z-index:
                5;

            width:
                100%;

            max-width:
                500px;

            margin:
                auto;

            padding:
                30px
                18px
                34px;

            text-align:
                center;

            border:
                1px solid
                rgba(223,190,125,0.15);

            border-radius:
                28px;

            background:

                linear-gradient(
                    145deg,
                    rgba(255,255,255,0.055),
                    rgba(255,255,255,0.018)
                );

            backdrop-filter:
                blur(16px);

            -webkit-backdrop-filter:
                blur(16px);

            box-shadow:
                0 30px 95px
                rgba(0,0,0,0.44);

            animation:
                memoriesEntrance
                1.1s
                cubic-bezier(.22,1,.36,1);
        }


        .memories-label {

            font-size:
                9px;

            letter-spacing:
                3px;

            color:
                #d5b77e;

            margin-bottom:
                16px;
        }


        .memories-symbol {

            width:
                70px;

            height:
                70px;

            margin:
                0
                auto
                17px;

            display:
                flex;

            align-items:
                center;

            justify-content:
                center;

            border-radius:
                50%;

            border:
                1px solid
                rgba(218,185,119,0.16);

            background:
                rgba(218,185,119,0.04);

            color:
                #dfc48d;

            font-family:
                "Cormorant Garamond",
                Georgia,
                serif;

            font-size:
                34px;

            animation:
                memoriesSymbol
                3s
                ease-in-out
                infinite;
        }


        .memories-card h2 {

            font-family:
                "Cormorant Garamond",
                Georgia,
                serif;

            font-size:
                clamp(
                    34px,
                    10vw,
                    52px
                );

            line-height:
                1;

            font-weight:
                500;

            color:
                #f8f0e2;
        }


        .memories-card h2 span {

            color:
                #d5a36e;

            font-style:
                italic;
        }


        .memories-divider {

            width:
                48px;

            height:
                1px;

            margin:
                20px
                auto
                23px;

            background:

                linear-gradient(
                    90deg,
                    transparent,
                    #d5b978,
                    transparent
                );
        }


        .memories-text {

            text-align:
                left;

            color:
                #d5c9ce;

            font-size:
                13px;

            line-height:
                2;

            white-space:
                pre-line;
        }


        .memories-quote {

            margin-top:
                27px;

            padding:
                20px
                14px;

            border-top:
                1px solid
                rgba(255,255,255,0.06);

            border-bottom:
                1px solid
                rgba(255,255,255,0.06);

            font-family:
                "Cormorant Garamond",
                Georgia,
                serif;

            font-size:
                21px;

            line-height:
                1.35;

            color:
                #c8b2b9;
        }


        .memories-quote span {

            color:
                #e0bd7e;
        }


        /* ==================================================
           GAME
        ================================================== */

        .memory-game {

            margin-top:
                28px;

            padding:
                21px
                13px
                18px;

            border:
                1px solid
                rgba(218,185,119,0.10);

            border-radius:
                21px;

            background:
                rgba(255,255,255,0.025);
        }


        .memory-game-label {

            font-size:
                9px;

            letter-spacing:
                3px;

            color:
                #d6b87b;
        }


        .memory-game > p {

            margin-top:
                9px;

            color:
                #aa999f;

            font-size:
                11px;

            line-height:
                1.7;
        }


        .memory-game-grid {

            display:
                grid;

            grid-template-columns:
                repeat(2, 1fr);

            gap:
                9px;

            margin-top:
                18px;
        }


        .memory-game-item {

            min-height:
                90px;

            border:
                1px solid
                rgba(218,185,119,0.09);

            border-radius:
                16px;

            background:
                rgba(255,255,255,0.025);

            color:
                #efe5d8;

            display:
                flex;

            flex-direction:
                column;

            align-items:
                center;

            justify-content:
                center;

            gap:
                7px;

            transition:

                transform
                .25s
                ease,

                background
                .3s
                ease,

                border-color
                .3s
                ease;
        }


        .memory-game-item:last-child {

            grid-column:
                span 2;
        }


        .memory-game-item span {

            font-size:
                26px;
        }


        .memory-game-item small {

            font-size:
                8px;

            letter-spacing:
                1.5px;

            color:
                #82747b;
        }


        .memory-game-item.opened {

            border-color:
                rgba(218,185,119,0.28);

            background:
                rgba(218,185,119,0.065);

            transform:
                translateY(-2px);
        }


        .memory-game-item.opened small {

            color:
                #d5bb89;
        }


        .memory-game-result {

            min-height:
                95px;

            margin-top:
                15px;

            padding:
                12px;

            display:
                flex;

            align-items:
                center;

            justify-content:
                center;

            border:
                1px solid
                rgba(255,255,255,0.05);

            border-radius:
                14px;

            color:
                #c7b7bd;

            font-size:
                11px;

            line-height:
                1.8;

            white-space:
                pre-line;
        }


        .memory-progress-text {

            margin-top:
                13px;

            font-size:
                8px;

            letter-spacing:
                2px;

            color:
                #796d72;
        }


        .memories-next {

            width:
                100%;

            min-height:
                56px;

            margin-top:
                13px;

            border:
                1px solid
                rgba(218,185,119,0.19);

            border-radius:
                14px;

            background:

                linear-gradient(
                    135deg,
                    rgba(190,105,139,0.13),
                    rgba(218,185,119,0.08)
                );

            color:
                #f4ebdf;

            font-size:
                10px;

            letter-spacing:
                1.7px;

            opacity:
                0;

            pointer-events:
                none;

            transform:
                translateY(10px);

            transition:

                opacity
                .7s
                ease,

                transform
                .7s
                ease;
        }


        .memories-next.show {

            opacity:
                1;

            pointer-events:
                auto;

            transform:
                translateY(0);
        }


        .memory-game-item:active,
        .memories-next:active {

            transform:
                scale(.97);
        }


        /* ==================================================
           BACKGROUND
        ================================================== */

        .memories-orb {

            position:
                absolute;

            border-radius:
                50%;

            filter:
                blur(65px);

            pointer-events:
                none;
        }


        .memories-orb-one {

            width:
                250px;

            height:
                250px;

            left:
                -95px;

            top:
                9%;

            background:
                rgba(189,94,125,0.09);

            animation:
                memoriesOrbOne
                8s
                ease-in-out
                infinite;
        }


        .memories-orb-two {

            width:
                280px;

            height:
                280px;

            right:
                -105px;

            bottom:
                3%;

            background:
                rgba(218,185,119,0.07);

            animation:
                memoriesOrbTwo
                9s
                ease-in-out
                infinite;
        }


        .memories-stars {

            position:
                absolute;

            inset:
                0;

            pointer-events:
                none;
        }


        .memories-stars span {

            position:
                absolute;

            color:
                rgba(228,207,165,0.60);

            opacity:
                0;

            animation:
                memoriesStar
                4s
                ease-in-out
                infinite;
        }


        .memories-stars span:nth-child(1) {

            left:
                8%;

            top:
                13%;
        }


        .memories-stars span:nth-child(2) {

            right:
                10%;

            top:
                18%;

            animation-delay:
                1s;
        }


        .memories-stars span:nth-child(3) {

            left:
                13%;

            bottom:
                20%;

            animation-delay:
                2s;
        }


        .memories-stars span:nth-child(4) {

            right:
                12%;

            bottom:
                17%;

            animation-delay:
                1.4s;
        }


        .memories-stars span:nth-child(5) {

            left:
                48%;

            top:
                8%;

            animation-delay:
                2.5s;
        }


        .memories-stars span:nth-child(6) {

            right:
                34%;

            bottom:
                9%;

            animation-delay:
                3s;
        }


        /* ==================================================
           ANIMATIONS
        ================================================== */

        @keyframes memoriesEntrance {

            from {

                opacity:
                    0;

                transform:
                    translateY(30px)
                    scale(.95);
            }

            to {

                opacity:
                    1;

                transform:
                    translateY(0)
                    scale(1);
            }
        }


        @keyframes memoriesSymbol {

            0%,
            100% {

                transform:
                    scale(1);
            }

            50% {

                transform:
                    scale(1.08);
            }
        }


        @keyframes memoriesOrbOne {

            0%,
            100% {

                transform:
                    translate(0,0)
                    scale(1);
            }

            50% {

                transform:
                    translate(40px,25px)
                    scale(1.18);
            }
        }


        @keyframes memoriesOrbTwo {

            0%,
            100% {

                transform:
                    translate(0,0)
                    scale(1);
            }

            50% {

                transform:
                    translate(-35px,-30px)
                    scale(1.16);
            }
        }


        @keyframes memoriesStar {

            0%,
            100% {

                opacity:
                    0;

                transform:
                    scale(.5)
                    rotate(0deg);
            }

            35% {

                opacity:
                    1;
            }

            60% {

                opacity:
                    .25;

                transform:
                    scale(1.25)
                    rotate(90deg);
            }

            80% {

                opacity:
                    .8;
            }
        }


        /* ==================================================
           MOBILE
        ================================================== */

        @media (max-width: 390px) {

            .memories-card {

                padding:
                    25px
                    14px
                    28px;
            }


            .memories-text {

                font-size:
                    12px;

                line-height:
                    1.9;
            }


            .memories-quote {

                font-size:
                    19px;
            }


            .memory-game {

                padding:
                    19px
                    11px
                    16px;
            }


            .memory-game-item {

                min-height:
                    84px;
            }
        }


        @media (min-width: 700px) {

            .memories-card {

                padding:
                    42px
                    30px
                    38px;
            }


            .memories-text {

                font-size:
                    14px;
            }


            .memory-game-item:hover {

                transform:
                    translateY(-4px);

                border-color:
                    rgba(218,185,119,0.23);

                background:
                    rgba(218,185,119,0.06);
            }


            .memories-next:hover {

                background:

                    linear-gradient(
                        135deg,
                        rgba(190,105,139,0.22),
                        rgba(218,185,119,0.15)
                    );
            }
        }

    </style>


    <script>

        const anniversaryPage5 =
            document.getElementById(
                "anniversaryPage5"
            );


        const memoryGameItems =
            document.querySelectorAll(
                ".memory-game-item"
            );


        const memoryGameResult =
            document.getElementById(
                "memoryGameResult"
            );


        const memoryProgressText =
            document.getElementById(
                "memoryProgressText"
            );


        const memoriesNext =
            document.getElementById(
                "memoriesNext"
            );


        const memoryMessages = [

            `MOMENT 01 🌙🤍

Kabhi kabhi ek normal sa din bhi special ban jata hai...

sirf isliye kyunki us din tum mere saath hoti ho.

Tumhari presence hi kaafi hai
kisi ordinary moment ko
beautiful memory banane ke liye. 🥹❤️`,

            `MOMENT 02 💬✨

Random conversations...
late replies...
silly topics...
aur woh talks jo khatam hi nahi hotin. 😂

Kabhi kabhi mujhe lagta hai
hum kuch bhi discuss kar sakte hain,
bas baat band nahi honi chahiye. 🤍`,

            `MOMENT 03 😂❤️

Hamari woh random hasi,
silly baatein,
aur woh moments jahan
hum khud nahi jaante ke
hum itna hans kyun rahe hain. 😭😂

Those are the moments
I secretly want to remember forever. 💗`,

            `MOMENT 04 🫶🏻🌙

Har difficult phase mein
support karna...

ek dusre ki baat sunna...

aur sirf itna keh dena,
“I'm here.”

Sometimes that little sentence
means more than everything. 🤍`,

            `MOMENT 05 ❤️♾️

Aur phir woh simple truth...

No matter how much time passes,
some people become memories.

But some people become
a part of your life.

And Sadaf,
you became both. 🥹❤️`

        ];


        let openedMemoryCount =
            0;


        /*
            PAGE 4 → PAGE 5
        */

        futureNext.addEventListener(
            "click",
            function () {

                anniversaryPage4.style.transition =
                    "opacity .9s ease, transform .9s ease";


                anniversaryPage4.style.opacity =
                    "0";


                anniversaryPage4.style.transform =
                    "scale(.97)";


                setTimeout(
                    function () {

                        anniversaryPage4.style.visibility =
                            "hidden";


                        anniversaryPage4.style.pointerEvents =
                            "none";


                        anniversaryPage5.classList.add(
                            "active"
                        );


                        anniversaryPage5.scrollTop =
                            0;

                    },
                    900
                );

            }
        );


        /*
            MEMORY GAME
        */

        memoryGameItems.forEach(
            function (
                item,
                index
            ) {

                item.addEventListener(
                    "click",
                    function () {

                        if (
                            item.classList.contains(
                                "opened"
                            )
                        ) {

                            return;

                        }


                        item.classList.add(
                            "opened"
                        );


                        openedMemoryCount++;


                        item.querySelector(
                            "small"
                        ).textContent =
                            "UNLOCKED 🤍";


                        memoryGameResult.textContent =
                            memoryMessages[
                                index
                            ];


                        memoryProgressText.textContent =

                            openedMemoryCount
                            +
                            " / 5 UNLOCKED";


                        if (
                            openedMemoryCount ===
                            5
                        ) {

                            memoryGameResult.textContent =

                                "All five moments unlocked. 🥹❤️\n\nAnd every one of them reminds me of the same thing...\nI'm grateful that I get to make these memories with you. 🤍";


                            memoriesNext.classList.add(
                                "show"
                            );

                        }

                    }
                );

            }
        );


        /*
            NEXT PAGE
        */

        memoriesNext.addEventListener(
            "click",
            function () {

                anniversaryPage5.style.transition =
                    "opacity .9s ease, transform .9s ease";


                anniversaryPage5.style.opacity =
                    "0";


                anniversaryPage5.style.transform =
                    "scale(1.03)";


                setTimeout(
                    function () {

                        anniversaryPage5.style.visibility =
                            "hidden";


                        anniversaryPage5.style.pointerEvents =
                            "none";

                    },
                    900
                );

            }
        );

    </script>
        <!-- ==================================================
         PAGE 6 : THE PROMISE
    ================================================== -->

    <section
        class="anniversary-page promise-page"
        id="anniversaryPage6"
    >

        <div class="promise-orb promise-orb-one"></div>
        <div class="promise-orb promise-orb-two"></div>


        <div class="promise-stars">

            <span>✦</span>
            <span>♡</span>
            <span>✧</span>
            <span>🤍</span>
            <span>✦</span>
            <span>♡</span>

        </div>


        <div class="promise-card">

            <div class="promise-label">
                CHAPTER SIX • THE PROMISE
            </div>


            <div class="promise-symbol">
                ∞
            </div>


            <h2>
                I Choose
                <span>Us</span> 🤍
            </h2>


            <div class="promise-divider"></div>


            <p class="promise-text">

Every moment and every day we have spent together is special to me and holds a beautiful place in my heart. 🤍

Our memories will always be among the most precious parts of my life. 📖❤️ And whenever I look back at everything we have shared, I realise how many little moments have slowly become the biggest parts of my happiness. 🥹✨

I want to spend a beautiful and peaceful life with you, standing beside each other and holding each other's hands through every phase of life. 🫶🏻🌙

I want to be there for the happy days, the difficult days, the confusing days, the exciting days and all the ordinary days in between.

Because honestly, even an ordinary day feels different when I know you're part of it. 🤍

Difficulties may come, and I know life won't always be easy. There will be situations we never expected, moments that challenge us, days when we feel tired, and times when we may not know what comes next. 🌧️

But I believe our love, trust, patience and support for each other will give us the strength to face them. ❤️

I don't expect us to be perfect.

I just want us to keep understanding each other.

To keep respecting each other.

To keep listening.

To keep forgiving.

To keep supporting.

And to keep choosing each other. 🤝🏻🤍

Together, we will overcome every challenge.

Together, we will create more memories.

Together, we will celebrate the wins.

Together, we will survive the difficult days.

And together, with Allah's help and blessings, I pray that our journey always remains beautiful, peaceful, strong and full of love. 🤲🏻❤️

I pray that no matter how much life changes around us, we never forget the two people who started this journey.

The two people who once talked about random things...

and somehow ended up becoming each other's home. 🥹🌙

I want our story to keep growing.

Not just in years...

but in memories.

In understanding.

In trust.

In laughter.

In peace.

In love. ❤️

And whenever we reach another anniversary, I hope we look back at this moment and smile because we made it through another chapter together.

Not because everything was perfect...

but because we never stopped choosing each other. 🤍♾️

            </p>


            <div class="promise-quote">

                “Whatever comes next...
                <br>

                <span>
                    I want to face it with you. 🤍
                </span>

            </div>


            <!-- ==================================================
                 PROMISE GAME
            ================================================== -->

            <div class="promise-game">

                <div class="promise-game-label">
                    UNLOCK MY PROMISES 🔐
                </div>


                <p>
                    Tap each promise...
                    <br>
                    and open a little piece of
                    what I want for us. 🥹❤️
                </p>


                <div
                    class="promise-grid"
                    id="promiseGrid"
                >

                    <button
                        class="promise-item"
                        data-promise="0"
                    >

                        <span>
                            🤝🏻
                        </span>

                        <small>
                            PROMISE 01
                        </small>

                    </button>


                    <button
                        class="promise-item"
                        data-promise="1"
                    >

                        <span>
                            🫶🏻
                        </span>

                        <small>
                            PROMISE 02
                        </small>

                    </button>


                    <button
                        class="promise-item"
                        data-promise="2"
                    >

                        <span>
                            🌙
                        </span>

                        <small>
                            PROMISE 03
                        </small>

                    </button>


                    <button
                        class="promise-item"
                        data-promise="3"
                    >

                        <span>
                            ♾️
                        </span>

                        <small>
                            PROMISE 04
                        </small>

                    </button>

                </div>


                <div
                    class="promise-result"
                    id="promiseResult"
                >
                    Open a promise... 🤍
                </div>


                <button
                    class="promise-next"
                    id="promiseNext"
                >
                    ONE LAST LETTER 💌
                </button>

            </div>

        </div>

    </section>


    <style>

        /* ==================================================
           PAGE
        ================================================== */

        .promise-page {

            opacity:
                0;

            visibility:
                hidden;

            pointer-events:
                none;

            background:

                radial-gradient(
                    circle at 50% 18%,
                    rgba(218,185,119,0.10),
                    transparent 30%
                ),

                radial-gradient(
                    circle at 12% 83%,
                    rgba(189,94,125,0.10),
                    transparent 31%
                ),

                #0b1224;

            transition:

                opacity
                1s
                ease,

                visibility
                1s
                ease;
        }


        .promise-page.active {

            opacity:
                1;

            visibility:
                visible;

            pointer-events:
                auto;
        }


        .promise-card {

            position:
                relative;

            z-index:
                5;

            width:
                100%;

            max-width:
                500px;

            margin:
                auto;

            padding:
                30px
                18px
                34px;

            text-align:
                center;

            border:
                1px solid
                rgba(223,190,125,0.15);

            border-radius:
                28px;

            background:

                linear-gradient(
                    145deg,
                    rgba(255,255,255,0.055),
                    rgba(255,255,255,0.018)
                );

            backdrop-filter:
                blur(16px);

            -webkit-backdrop-filter:
                blur(16px);

            box-shadow:
                0 30px 95px
                rgba(0,0,0,0.44);

            animation:
                promiseEntrance
                1.1s
                cubic-bezier(.22,1,.36,1);
        }


        .promise-label {

            font-size:
                9px;

            letter-spacing:
                3px;

            color:
                #d5b77e;

            margin-bottom:
                16px;
        }


        .promise-symbol {

            width:
                70px;

            height:
                70px;

            margin:
                0
                auto
                17px;

            display:
                flex;

            align-items:
                center;

            justify-content:
                center;

            border-radius:
                50%;

            border:
                1px solid
                rgba(218,185,119,0.17);

            color:
                #dfc48d;

            background:
                rgba(218,185,119,0.04);

            font-family:
                "Cormorant Garamond",
                Georgia,
                serif;

            font-size:
                34px;

            animation:
                promiseSymbol
                3s
                ease-in-out
                infinite;
        }


        .promise-card h2 {

            font-family:
                "Cormorant Garamond",
                Georgia,
                serif;

            font-size:
                clamp(
                    35px,
                    10vw,
                    52px
                );

            line-height:
                1;

            font-weight:
                500;

            color:
                #f8f0e2;
        }


        .promise-card h2 span {

            color:
                #d5a36e;

            font-style:
                italic;
        }


        .promise-divider {

            width:
                48px;

            height:
                1px;

            margin:
                20px
                auto
                23px;

            background:

                linear-gradient(
                    90deg,
                    transparent,
                    #d5b978,
                    transparent
                );
        }


        .promise-text {

            text-align:
                left;

            color:
                #d5c9ce;

            font-size:
                13px;

            line-height:
                2;

            white-space:
                pre-line;
        }


        .promise-quote {

            margin-top:
                27px;

            padding:
                20px
                14px;

            border-top:
                1px solid
                rgba(255,255,255,0.06);

            border-bottom:
                1px solid
                rgba(255,255,255,0.06);

            font-family:
                "Cormorant Garamond",
                Georgia,
                serif;

            font-size:
                21px;

            line-height:
                1.35;

            color:
                #c8b2b9;
        }


        .promise-quote span {

            color:
                #e0bd7e;
        }


        /* ==================================================
           PROMISE GAME
        ================================================== */

        .promise-game {

            margin-top:
                28px;

            padding:
                21px
                13px
                18px;

            border:
                1px solid
                rgba(218,185,119,0.10);

            border-radius:
                21px;

            background:
                rgba(255,255,255,0.025);
        }


        .promise-game-label {

            font-size:
                9px;

            letter-spacing:
                3px;

            color:
                #d6b87b;
        }


        .promise-game > p {

            margin-top:
                9px;

            color:
                #aa999f;

            font-size:
                11px;

            line-height:
                1.7;
        }


        .promise-grid {

            display:
                grid;

            grid-template-columns:
                repeat(2, 1fr);

            gap:
                9px;

            margin-top:
                18px;
        }


        .promise-item {

            min-height:
                94px;

            border:
                1px solid
                rgba(218,185,119,0.09);

            border-radius:
                16px;

            background:
                rgba(255,255,255,0.025);

            color:
                #eee4d8;

            display:
                flex;

            flex-direction:
                column;

            align-items:
                center;

            justify-content:
                center;

            gap:
                7px;

            transition:

                transform
                .25s
                ease,

                background
                .3s
                ease,

                border-color
                .3s
                ease;
        }


        .promise-item span {

            font-size:
                26px;
        }


        .promise-item small {

            font-size:
                8px;

            letter-spacing:
                1.5px;

            color:
                #82747b;
        }


        .promise-item.opened {

            border-color:
                rgba(218,185,119,0.28);

            background:
                rgba(218,185,119,0.065);

            transform:
                translateY(-3px);
        }


        .promise-item.opened small {

            color:
                #d5bb89;
        }


        .promise-result {

            min-height:
                105px;

            margin-top:
                15px;

            padding:
                12px;

            display:
                flex;

            align-items:
                center;

            justify-content:
                center;

            text-align:
                center;

            border:
                1px solid
                rgba(255,255,255,0.05);

            border-radius:
                14px;

            color:
                #c7b7bd;

            font-size:
                11px;

            line-height:
                1.8;

            white-space:
                pre-line;
        }


        .promise-next {

            width:
                100%;

            min-height:
                56px;

            margin-top:
                13px;

            border:
                1px solid
                rgba(218,185,119,0.19);

            border-radius:
                14px;

            background:

                linear-gradient(
                    135deg,
                    rgba(190,105,139,0.13),
                    rgba(218,185,119,0.08)
                );

            color:
                #f4ebdf;

            font-size:
                10px;

            letter-spacing:
                1.7px;

            opacity:
                0;

            pointer-events:
                none;

            transform:
                translateY(10px);

            transition:

                opacity
                .7s
                ease,

                transform
                .7s
                ease;
        }


        .promise-next.show {

            opacity:
                1;

            pointer-events:
                auto;

            transform:
                translateY(0);
        }


        .promise-item:active,
        .promise-next:active {

            transform:
                scale(.97);
        }


        /* ==================================================
           BACKGROUND
        ================================================== */

        .promise-orb {

            position:
                absolute;

            border-radius:
                50%;

            filter:
                blur(65px);

            pointer-events:
                none;
        }


        .promise-orb-one {

            width:
                250px;

            height:
                250px;

            left:
                -95px;

            top:
                9%;

            background:
                rgba(189,94,125,0.09);

            animation:
                promiseOrbOne
                8s
                ease-in-out
                infinite;
        }


        .promise-orb-two {

            width:
                280px;

            height:
                280px;

            right:
                -110px;

            bottom:
                3%;

            background:
                rgba(218,185,119,0.07);

            animation:
                promiseOrbTwo
                9s
                ease-in-out
                infinite;
        }


        .promise-stars {

            position:
                absolute;

            inset:
                0;

            pointer-events:
                none;
        }


        .promise-stars span {

            position:
                absolute;

            color:
                rgba(228,207,165,0.60);

            opacity:
                0;

            animation:
                promiseStar
                4s
                ease-in-out
                infinite;
        }


        .promise-stars span:nth-child(1) {
            left: 8%;
            top: 13%;
        }

        .promise-stars span:nth-child(2) {
            right: 10%;
            top: 18%;
            animation-delay: 1s;
        }

        .promise-stars span:nth-child(3) {
            left: 13%;
            bottom: 20%;
            animation-delay: 2s;
        }

        .promise-stars span:nth-child(4) {
            right: 12%;
            bottom: 17%;
            animation-delay: 1.4s;
        }

        .promise-stars span:nth-child(5) {
            left: 48%;
            top: 8%;
            animation-delay: 2.5s;
        }

        .promise-stars span:nth-child(6) {
            right: 34%;
            bottom: 9%;
            animation-delay: 3s;
        }


        /* ==================================================
           ANIMATIONS
        ================================================== */

        @keyframes promiseEntrance {

            from {
                opacity: 0;

                transform:
                    translateY(30px)
                    scale(.95);
            }

            to {
                opacity: 1;

                transform:
                    translateY(0)
                    scale(1);
            }
        }


        @keyframes promiseSymbol {

            0%,
            100% {
                transform:
                    scale(1);
            }

            50% {
                transform:
                    scale(1.08);
            }
        }


        @keyframes promiseOrbOne {

            0%,
            100% {
                transform:
                    translate(0,0)
                    scale(1);
            }

            50% {
                transform:
                    translate(40px,25px)
                    scale(1.18);
            }
        }


        @keyframes promiseOrbTwo {

            0%,
            100% {
                transform:
                    translate(0,0)
                    scale(1);
            }

            50% {
                transform:
                    translate(-35px,-30px)
                    scale(1.16);
            }
        }


        @keyframes promiseStar {

            0%,
            100% {
                opacity: 0;

                transform:
                    scale(.5)
                    rotate(0deg);
            }

            35% {
                opacity: 1;
            }

            60% {
                opacity: .25;

                transform:
                    scale(1.25)
                    rotate(90deg);
            }

            80% {
                opacity: .8;
            }
        }


        /* ==================================================
           MOBILE
        ================================================== */

        @media (max-width: 390px) {

            .promise-card {
                padding:
                    25px
                    14px
                    28px;
            }

            .promise-text {
                font-size:
                    12px;

                line-height:
                    1.9;
            }

            .promise-quote {
                font-size:
                    19px;
            }

            .promise-game {
                padding:
                    19px
                    11px
                    16px;
            }

        }


        @media (min-width: 700px) {

            .promise-card {
                padding:
                    42px
                    30px
                    38px;
            }

            .promise-text {
                font-size:
                    14px;
            }

            .promise-item:hover {
                transform:
                    translateY(-4px);

                border-color:
                    rgba(218,185,119,0.23);

                background:
                    rgba(218,185,119,0.06);
            }

            .promise-next:hover {
                background:
                    linear-gradient(
                        135deg,
                        rgba(190,105,139,0.22),
                        rgba(218,185,119,0.15)
                    );
            }

        }

    </style>


    <script>

        const anniversaryPage6 =
            document.getElementById(
                "anniversaryPage6"
            );


        const promiseItems =
            document.querySelectorAll(
                ".promise-item"
            );


        const promiseResult =
            document.getElementById(
                "promiseResult"
            );


        const promiseNext =
            document.getElementById(
                "promiseNext"
            );


        const promiseMessages = [

            `PROMISE 01 🤝🏻❤️

I promise to keep trying to understand you.

Not just to listen to your words,
but to understand what your heart is trying to say.

Even when it's difficult,
I'll choose understanding over ego. 🤍`,

            `PROMISE 02 🫶🏻

I promise to support you.

Your dreams will matter to me.
Your happiness will matter to me.
And whenever life becomes heavy,
I want you to know that
you don't have to carry everything alone. ❤️`,

            `PROMISE 03 🌙🤍

I promise to value the little things.

Your random messages.
Your silly बातें.
Your mood changes.
Your laughter.
Your silence.

Because someday,
those little things will be
the memories we miss the most. 🥹`,

            `PROMISE 04 ♾️❤️

And the biggest promise...

No matter how much time passes,
I hope we always remember
why we chose each other.

I hope we keep choosing
each other again and again.

Through every chapter.
Through every season.
Through everything. 🤍`

        ];


        let openedPromises =
            0;


        /*
            PAGE 5 → PAGE 6
        */

        memoriesNext.addEventListener(
            "click",
            function () {

                anniversaryPage5.style.transition =
                    "opacity .9s ease, transform .9s ease";


                anniversaryPage5.style.opacity =
                    "0";


                anniversaryPage5.style.transform =
                    "scale(.97)";


                setTimeout(
                    function () {

                        anniversaryPage5.style.visibility =
                            "hidden";


                        anniversaryPage5.style.pointerEvents =
                            "none";


                        anniversaryPage6.classList.add(
                            "active"
                        );


                        anniversaryPage6.scrollTop =
                            0;

                    },
                    900
                );

            }
        );


        /*
            PROMISE GAME
        */

        promiseItems.forEach(
            function (
                item,
                index
            ) {

                item.addEventListener(
                    "click",
                    function () {

                        if (
                            item.classList.contains(
                                "opened"
                            )
                        ) {

                            return;

                        }


                        item.classList.add(
                            "opened"
                        );


                        openedPromises++;


                        item.querySelector(
                            "small"
                        ).textContent =
                            "UNLOCKED 🤍";


                        promiseResult.textContent =
                            promiseMessages[
                                index
                            ];


                        if (
                            openedPromises === 4
                        ) {

                            promiseResult.textContent =

                                "All my promises are unlocked. 🥹❤️\n\nBut there is one final thing I want you to read...\nA letter, from my heart to yours. 💌";


                            promiseNext.classList.add(
                                "show"
                            );

                        }

                    }
                );

            }
        );


        /*
            FINAL LETTER WILL BE ADDED
            IN PART 7.
        */

        promiseNext.addEventListener(
            "click",
            function () {

                anniversaryPage6.style.transition =
                    "opacity .9s ease, transform .9s ease";


                anniversaryPage6.style.opacity =
                    "0";


                anniversaryPage6.style.transform =
                    "scale(1.03)";


                setTimeout(
                    function () {

                        anniversaryPage6.style.visibility =
                            "hidden";


                        anniversaryPage6.style.pointerEvents =
                            "none";

                    },
                    900
                );

            }
        );

    </script>
        <!-- ==================================================
         PAGE 7 : FINAL ANNIVERSARY LETTER
    ================================================== -->

    <section
        class="anniversary-page final-letter-page"
        id="anniversaryPage7"
    >

        <div class="final-letter-orb final-orb-one"></div>
        <div class="final-letter-orb final-orb-two"></div>


        <div class="final-letter-particles">

            <span>♡</span>
            <span>✦</span>
            <span>✧</span>
            <span>🤍</span>
            <span>✦</span>
            <span>♡</span>
            <span>✨</span>

        </div>


        <div class="final-letter-card">

            <div class="final-letter-label">
                THE FINAL CHAPTER
            </div>


            <div class="anniversary-final-symbol">
                ∞
            </div>


            <h2>
                Happy
                <span>Anniversary</span>
                Sadaf 🤍
            </h2>


            <p class="final-intro">
                One last letter...
                <br>
                from my heart to yours. 💌
            </p>


            <!-- ==========================================
                 ENVELOPE
            ========================================== -->

            <div
                class="anniversary-envelope"
                id="anniversaryEnvelope"
            >

                <div class="envelope-back-final"></div>


                <div
                    class="anniversary-paper"
                    id="anniversaryPaper"
                >

                    <div class="paper-symbol">
                        ♡
                    </div>


                    <div class="paper-heading">
                        For My Sadaf
                    </div>


                    <div class="paper-divider-final"></div>


                    <p
                        class="paper-text-final"
                        id="paperTextFinal"
                    ></p>


                    <div
                        class="paper-sign-final"
                        id="paperSignFinal"
                    >
                        With all my heart,
                        <br>
                        Always yours. 🤍
                    </div>

                </div>


                <div class="final-envelope-flap"></div>


                <div class="final-envelope-front"></div>


                <div class="final-envelope-seal">
                    🤍
                </div>

            </div>


            <button
                class="open-final-letter"
                id="openFinalLetter"
            >
                OPEN MY LETTER 💌
            </button>


            <div
                class="anniversary-final-message"
                id="anniversaryFinalMessage"
            >
                HAPPY ANNIVERSARY,
                SADAF. 🤍♾️
            </div>

        </div>

    </section>


    <style>

        /* ==================================================
           PAGE
        ================================================== */

        .final-letter-page {

            opacity:
                0;

            visibility:
                hidden;

            pointer-events:
                none;

            background:

                radial-gradient(
                    circle at 50% 20%,
                    rgba(218,185,119,0.12),
                    transparent 31%
                ),

                radial-gradient(
                    circle at 12% 82%,
                    rgba(189,94,125,0.11),
                    transparent 30%
                ),

                #0b1224;

            transition:

                opacity
                1s
                ease,

                visibility
                1s
                ease;
        }


        .final-letter-page.active {

            opacity:
                1;

            visibility:
                visible;

            pointer-events:
                auto;
        }


        .final-letter-card {

            position:
                relative;

            z-index:
                5;

            width:
                100%;

            max-width:
                490px;

            margin:
                auto;

            padding:
                28px
                17px
                45px;

            text-align:
                center;

            border:
                1px solid
                rgba(223,190,125,0.16);

            border-radius:
                28px;

            background:

                linear-gradient(
                    145deg,
                    rgba(255,255,255,0.055),
                    rgba(255,255,255,0.018)
                );

            backdrop-filter:
                blur(16px);

            -webkit-backdrop-filter:
                blur(16px);

            box-shadow:

                0 30px 95px
                rgba(0,0,0,0.46),

                inset
                0 1px 0
                rgba(255,255,255,0.035);

            animation:
                finalLetterEntrance
                1.2s
                cubic-bezier(.22,1,.36,1);
        }


        .final-letter-label {

            font-size:
                9px;

            letter-spacing:
                3px;

            color:
                #d5b77e;

            margin-bottom:
                17px;
        }


        .anniversary-final-symbol {

            width:
                72px;

            height:
                72px;

            margin:
                0
                auto
                17px;

            display:
                flex;

            align-items:
                center;

            justify-content:
                center;

            border-radius:
                50%;

            border:
                1px solid
                rgba(218,185,119,0.18);

            background:
                rgba(218,185,119,0.045);

            color:
                #dfc48d;

            font-family:
                "Cormorant Garamond",
                Georgia,
                serif;

            font-size:
                36px;

            animation:
                finalSymbolPulse
                3s
                ease-in-out
                infinite;
        }


        .final-letter-card h2 {

            font-family:
                "Cormorant Garamond",
                Georgia,
                serif;

            font-size:
                clamp(
                    36px,
                    10vw,
                    54px
                );

            line-height:
                .98;

            font-weight:
                500;

            color:
                #f8f0e2;
        }


        .final-letter-card h2 span {

            display:
                block;

            margin-top:
                6px;

            color:
                #d5a36e;

            font-style:
                italic;
        }


        .final-intro {

            margin-top:
                15px;

            color:
                #bca9af;

            font-size:
                12px;

            line-height:
                1.8;
        }


        /* ==================================================
           ENVELOPE
        ================================================== */

        .anniversary-envelope {

            position:
                relative;

            width:
                100%;

            max-width:
                370px;

            height:
                295px;

            margin:
                32px auto 20px;

            perspective:
                1200px;
        }


        .envelope-back-final {

            position:
                absolute;

            inset:
                0;

            border-radius:
                18px;

            background:

                linear-gradient(
                    145deg,
                    #e7c796,
                    #af7d69
                );

            box-shadow:
                0 30px 70px
                rgba(0,0,0,.46);

            z-index:
                1;
        }


        .final-envelope-front {

            position:
                absolute;

            left:
                0;

            right:
                0;

            bottom:
                0;

            height:
                58%;

            z-index:
                6;

            background:

                linear-gradient(
                    145deg,
                    #c99b7a,
                    #93645e
                );

            clip-path:

                polygon(
                    0 0,
                    50% 57%,
                    100% 0,
                    100% 100%,
                    0 100%
                );

            border-radius:
                0
                0
                18px
                18px;

            transition:
                opacity
                .8s
                ease;
        }


        .final-envelope-flap {

            position:
                absolute;

            left:
                0;

            right:
                0;

            top:
                0;

            height:
                58%;

            z-index:
                8;

            transform-origin:
                top center;

            background:

                linear-gradient(
                    145deg,
                    #f3d7a7,
                    #c79a7e
                );

            clip-path:

                polygon(
                    0 0,
                    100% 0,
                    50% 80%
                );

            border-radius:
                18px
                18px
                0
                0;

            transition:

                transform
                1.1s
                cubic-bezier(.22,1,.36,1),

                opacity
                .8s
                ease;
        }


        .final-envelope-seal {

            position:
                absolute;

            left:
                50%;

            top:
                49%;

            width:
                50px;

            height:
                50px;

            transform:
                translate(-50%,-50%);

            z-index:
                10;

            display:
                flex;

            align-items:
                center;

            justify-content:
                center;

            border-radius:
                50%;

            background:
                rgba(11,18,36,.22);

            border:
                1px solid
                rgba(255,255,255,.18);

            color:
                #f3dfb4;

            font-size:
                22px;

            box-shadow:
                0 0 25px
                rgba(218,185,119,.10);

            transition:

                opacity
                .5s
                ease,

                transform
                .7s
                ease;
        }


        /* ==================================================
           PAPER
        ================================================== */

        .anniversary-paper {

            position:
                absolute;

            left:
                7%;

            right:
                7%;

            top:
                12px;

            height:
                265px;

            padding:
                24px
                18px;

            overflow-y:
                auto;

            border-radius:
                13px;

            background:

                linear-gradient(
                    180deg,
                    #fffaf0,
                    #f3e8d7
                );

            color:
                #574542;

            z-index:
                4;

            opacity:
                0;

            transform:
                translateY(88px);

            transition:

                transform
                1.2s
                cubic-bezier(.22,1,.36,1),

                opacity
                .8s
                ease;

            box-shadow:
                0 15px 35px
                rgba(0,0,0,.18);
        }


        .anniversary-envelope.opened
        .anniversary-paper {

            opacity:
                1;

            transform:
                translateY(-188px);
        }


        .anniversary-envelope.opened
        .final-envelope-flap {

            transform:
                rotateX(180deg);

            opacity:
                .15;
        }


        .anniversary-envelope.opened
        .final-envelope-front {

            opacity:
                .08;
        }


        .anniversary-envelope.opened
        .final-envelope-seal {

            opacity:
                0;

            transform:

                translate(-50%,-50%)
                scale(.35);
        }


        .paper-symbol {

            font-size:
                26px;

            color:
                #b98678;

            margin-bottom:
                7px;
        }


        .paper-heading {

            font-family:
                "Cormorant Garamond",
                Georgia,
                serif;

            font-size:
                24px;

            font-weight:
                600;

            color:
                #76514a;
        }


        .paper-divider-final {

            width:
                48px;

            height:
                1px;

            margin:
                11px auto 16px;

            background:
                #c8a274;
        }


        .paper-text-final {

            min-height:
                150px;

            font-size:
                12px;

            line-height:
                1.9;

            color:
                #634c49;

            white-space:
                pre-line;

            text-align:
                center;
        }


        .paper-sign-final {

            margin-top:
                18px;

            font-family:
                "Cormorant Garamond",
                Georgia,
                serif;

            font-size:
                18px;

            line-height:
                1.4;

            color:
                #986c63;

            font-style:
                italic;
        }


        /* ==================================================
           BUTTON
        ================================================== */

        .open-final-letter {

            width:
                100%;

            min-height:
                58px;

            border:
                1px solid
                rgba(218,185,119,0.23);

            border-radius:
                15px;

            background:

                linear-gradient(
                    135deg,
                    rgba(190,105,139,0.14),
                    rgba(218,185,119,0.09)
                );

            color:
                #f7eee2;

            font-size:
                10px;

            letter-spacing:
                2px;

            transition:

                transform
                .2s
                ease,

                opacity
                .6s
                ease,

                background
                .3s
                ease;
        }


        .open-final-letter:active {

            transform:
                scale(.97);
        }


        .open-final-letter.hidden {

            opacity:
                0;

            pointer-events:
                none;
        }


        .anniversary-final-message {

            margin-top:
                25px;

            font-family:
                "Cormorant Garamond",
                Georgia,
                serif;

            font-size:
                25px;

            line-height:
                1.1;

            color:
                #dabe84;

            opacity:
                0;

            transform:
                translateY(12px)
                scale(.96);

            transition:

                opacity
                1s
                ease,

                transform
                1s
                ease;
        }


        .anniversary-final-message.show {

            opacity:
                1;

            transform:
                translateY(0)
                scale(1);
        }


        /* ==================================================
           PARTICLES
        ================================================== */

        .final-letter-particle {

            position:
                fixed;

            z-index:
                300;

            pointer-events:
                none;

            font-size:
                17px;

            animation:
                finalParticleMove
                1.3s
                ease-out
                forwards;
        }


        /* ==================================================
           BACKGROUND
        ================================================== */

        .final-letter-orb {

            position:
                absolute;

            border-radius:
                50%;

            filter:
                blur(65px);

            pointer-events:
                none;
        }


        .final-orb-one {

            width:
                260px;

            height:
                260px;

            left:
                -100px;

            top:
                8%;

            background:
                rgba(189,94,125,.10);

            animation:
                finalOrbOne
                8s
                ease-in-out
                infinite;
        }


        .final-orb-two {

            width:
                290px;

            height:
                290px;

            right:
                -110px;

            bottom:
                3%;

            background:
                rgba(218,185,119,.08);

            animation:
                finalOrbTwo
                9s
                ease-in-out
                infinite;
        }


        .final-letter-particles {

            position:
                absolute;

            inset:
                0;

            pointer-events:
                none;
        }


        .final-letter-particles span {

            position:
                absolute;

            color:
                rgba(229,208,166,.62);

            opacity:
                0;

            animation:
                finalStarFloat
                4s
                ease-in-out
                infinite;
        }


        .final-letter-particles span:nth-child(1) {
            left: 7%;
            top: 13%;
        }

        .final-letter-particles span:nth-child(2) {
            right: 9%;
            top: 19%;
            animation-delay: 1s;
        }

        .final-letter-particles span:nth-child(3) {
            left: 12%;
            bottom: 20%;
            animation-delay: 2s;
        }

        .final-letter-particles span:nth-child(4) {
            right: 12%;
            bottom: 16%;
            animation-delay: 1.4s;
        }

        .final-letter-particles span:nth-child(5) {
            left: 48%;
            top: 8%;
            animation-delay: 2.5s;
        }

        .final-letter-particles span:nth-child(6) {
            right: 33%;
            bottom: 9%;
            animation-delay: 3s;
        }

        .final-letter-particles span:nth-child(7) {
            left: 25%;
            top: 29%;
            animation-delay: 1.7s;
        }


        /* ==================================================
           ANIMATIONS
        ================================================== */

        @keyframes finalLetterEntrance {

            from {

                opacity:
                    0;

                transform:
                    translateY(30px)
                    scale(.95);
            }

            to {

                opacity:
                    1;

                transform:
                    translateY(0)
                    scale(1);
            }
        }


        @keyframes finalSymbolPulse {

            0%,
            100% {

                transform:
                    scale(1);
            }

            50% {

                transform:
                    scale(1.08);
            }
        }


        @keyframes finalOrbOne {

            0%,
            100% {

                transform:
                    translate(0,0)
                    scale(1);
            }

            50% {

                transform:
                    translate(40px,25px)
                    scale(1.18);
            }
        }


        @keyframes finalOrbTwo {

            0%,
            100% {

                transform:
                    translate(0,0)
                    scale(1);
            }

            50% {

                transform:
                    translate(-35px,-30px)
                    scale(1.17);
            }
        }


        @keyframes finalStarFloat {

            0%,
            100% {

                opacity:
                    0;

                transform:
                    scale(.5)
                    rotate(0deg);
            }

            35% {

                opacity:
                    1;
            }

            60% {

                opacity:
                    .25;

                transform:
                    scale(1.25)
                    rotate(90deg);
            }

            80% {

                opacity:
                    .8;
            }
        }


        @keyframes finalParticleMove {

            0% {

                opacity:
                    1;

                transform:
                    translate(0,0)
                    scale(.5)
                    rotate(0deg);
            }

            100% {

                opacity:
                    0;

                transform:
                    translate(
                        var(--px),
                        var(--py)
                    )
                    scale(1.5)
                    rotate(var(--pr));
            }
        }


        /* ==================================================
           MOBILE
        ================================================== */

        @media (max-width: 390px) {

            .final-letter-card {

                padding:
                    25px
                    14px
                    40px;
            }


            .anniversary-paper {

                height:
                    250px;

                padding:
                    21px
                    15px;
            }


            .paper-text-final {

                font-size:
                    11px;

                line-height:
                    1.8;
            }


            .paper-sign-final {

                font-size:
                    17px;
            }
        }


        @media (min-width: 700px) {

            .final-letter-card {

                padding:
                    42px
                    30px
                    45px;
            }


            .paper-text-final {

                font-size:
                    13px;
            }


            .open-final-letter:hover {

                background:

                    linear-gradient(
                        135deg,
                        rgba(190,105,139,0.23),
                        rgba(218,185,119,0.15)
                    );
            }
        }

    </style>


    <script>

        const anniversaryPage7 =
            document.getElementById(
                "anniversaryPage7"
            );


        const anniversaryEnvelope =
            document.getElementById(
                "anniversaryEnvelope"
            );


        const openFinalLetter =
            document.getElementById(
                "openFinalLetter"
            );


        const paperTextFinal =
            document.getElementById(
                "paperTextFinal"
            );


        const anniversaryFinalMessage =
            document.getElementById(
                "anniversaryFinalMessage"
            );


        /*
            COMPLETE FINAL MESSAGE
        */

        const finalAnniversaryText =

`In the end, I just want you to know how grateful I am that our paths crossed and that you became such an important part of my life. 🤍

I don't know exactly where every road will take us, or what the future will bring, but I do know that meeting you and having you become a part of my life is something I will always be thankful for. 🥹❤️

No matter how many memories we make or how much time passes, I hope we always choose to understand, respect, and support each other. 🤝🏻🤍

I hope we never lose the friendship that started everything.

I hope we never stop talking about random things.

I hope we never stop laughing at things that nobody else would understand. 😂

I hope we never stop being there for each other when life becomes difficult.

And I hope we never forget how beautifully our journey began. 🌙✨

I pray that Allah keeps our bond strong, protects our happiness, guides us towards what is best, and fills our journey with peace, happiness and countless beautiful moments. 🤲🏻❤️

May Allah bless every step we take, every dream we chase, and every chapter that comes next. 🤍

I hope years from now, when we look back at this journey, we still smile at how it all started.

Two people who started as friends...

sharing random बातें...

talking about everything...

and somehow, somewhere along the way,

became something much more beautiful. 🥹❤️

Sadaf, you will always have a very special place in my heart.

Not just because of the memories we've already made...

but because of all the memories I still hope we make together. 🤍♾️

Happy First Anniversary, Sadaf. ❤️

Here's to our beginning,
our memories,
our present,
and every beautiful chapter still waiting for us. 🥂🤍`;


        /*
            PAGE 6 → FINAL LETTER
        */

        promiseNext.addEventListener(
            "click",
            function () {

                anniversaryPage6.style.transition =
                    "opacity .9s ease, transform .9s ease";


                anniversaryPage6.style.opacity =
                    "0";


                anniversaryPage6.style.transform =
                    "scale(.96)";


                setTimeout(
                    function () {

                        anniversaryPage6.style.visibility =
                            "hidden";


                        anniversaryPage6.style.pointerEvents =
                            "none";


                        anniversaryPage7.classList.add(
                            "active"
                        );


                        anniversaryPage7.scrollTop =
                            0;

                    },
                    900
                );

            }
        );


        /*
            CREATE FINAL PARTICLES
        */

        function createFinalLetterParticles() {

            const symbols = [
                "🤍",
                "♡",
                "✨",
                "✦",
                "💗",
                "🌙"
            ];


            const rect =
                anniversaryEnvelope
                    .getBoundingClientRect();


            const centerX =
                rect.left +
                rect.width / 2;


            const centerY =
                rect.top +
                rect.height / 2;


            for (
                let i = 0;
                i < 25;
                i++
            ) {

                const particle =
                    document.createElement(
                        "div"
                    );


                particle.className =
                    "final-letter-particle";


                particle.textContent =
                    symbols[
                        Math.floor(
                            Math.random()
                            *
                            symbols.length
                        )
                    ];


                particle.style.left =
                    centerX
                    +
                    "px";


                particle.style.top =
                    centerY
                    +
                    "px";


                particle.style.setProperty(
                    "--px",
                    (
                        (Math.random() - .5)
                        * 250
                    )
                    +
                    "px"
                );


                particle.style.setProperty(
                    "--py",
                    (
                        (Math.random() - .5)
                        * 220
                    )
                    +
                    "px"
                );


                particle.style.setProperty(
                    "--pr",
                    (
                        (Math.random() - .5)
                        * 160
                    )
                    +
                    "deg"
                );


                document.body.appendChild(
                    particle
                );


                setTimeout(
                    function () {

                        particle.remove();

                    },
                    1400
                );

            }
        }


        /*
            TYPEWRITER
        */

        function typeFinalAnniversaryLetter() {

            paperTextFinal.textContent =
                "";


            let index =
                0;


            const typing =
                setInterval(
                    function () {

                        paperTextFinal.textContent +=
                            finalAnniversaryText.charAt(
                                index
                            );


                        index++;


                        if (
                            index >=
                            finalAnniversaryText.length
                        ) {

                            clearInterval(
                                typing
                            );


                            setTimeout(
                                function () {

                                    anniversaryFinalMessage.classList.add(
                                        "show"
                                    );

                                },
                                700
                            );

                        }

                    },
                    18
                );

        }


        /*
            OPEN LETTER
        */

        openFinalLetter.addEventListener(
            "click",
            function () {

                anniversaryEnvelope.classList.add(
                    "opened"
                );


                openFinalLetter.classList.add(
                    "hidden"
                );


                createFinalLetterParticles();


                setTimeout(
                    function () {

                        typeFinalAnniversaryLetter();

                    },
                    900
                );

            }
        );

    </script>
        <!-- ==================================================
         FINAL MOBILE POLISH + CLOSE
    ================================================== -->

    <style>

        /* ==================================================
           FINAL MOBILE EXPERIENCE
        ================================================== */

        html,
        body {

            width:
                100%;

            min-height:
                100%;

            max-width:
                100%;

        }


        body {

            -webkit-text-size-adjust:
                100%;

            overscroll-behavior:
                none;

            -webkit-font-smoothing:
                antialiased;
        }


        .anniversary-page {

            width:
                100%;

            min-height:
                100dvh;

            height:
                100dvh;

            padding-top:
                max(
                    14px,
                    env(safe-area-inset-top)
                );

            padding-bottom:
                max(
                    14px,
                    env(safe-area-inset-bottom)
                );

            overflow-y:
                auto;

            overflow-x:
                hidden;

            -webkit-overflow-scrolling:
                touch;

            overscroll-behavior:
                contain;

            scrollbar-width:
                none;
        }


        .anniversary-page::-webkit-scrollbar {

            display:
                none;
        }


        /* ==================================================
           EASY MOBILE TAPS
        ================================================== */

        button {

            min-height:
                56px;

            touch-action:
                manipulation;

            -webkit-user-select:
                none;

            user-select:
                none;
        }


        .future-dream,
        .memory-game-item,
        .promise-item,
        .love-click-button,
        .love-game-next,
        .future-next,
        .memories-next,
        .promise-next,
        .anniversary-next,
        .gratitude-next,
        .open-final-letter {

            touch-action:
                manipulation;
        }


        /* ==================================================
           SMALL PHONES
        ================================================== */

        @media (max-width: 390px) {

            .anniversary-card,
            .gratitude-card,
            .love-game-card,
            .future-card,
            .memories-card,
            .promise-card,
            .final-letter-card {

                max-width:
                    100%;

            }


            .anniversary-page {

                padding-left:
                    11px;

                padding-right:
                    11px;
            }


            .story-panel,
            .future-game,
            .memory-game,
            .promise-game {

                border-radius:
                    18px;
            }


            .anniversary-card h1 {

                font-size:
                    38px;
            }


            .gratitude-text,
            .future-text,
            .memories-text,
            .promise-text {

                font-size:
                    12px;

                line-height:
                    1.9;
            }


            .anniversary-envelope {

                transform:
                    scale(.92);

                transform-origin:
                    center top;

                margin-bottom:
                    -20px;
            }


            .anniversary-paper {

                font-size:
                    11px;
            }

        }


        /* ==================================================
           VERY SMALL PHONES
        ================================================== */

        @media (max-width: 350px) {

            .anniversary-card,
            .gratitude-card,
            .love-game-card,
            .future-card,
            .memories-card,
            .promise-card,
            .final-letter-card {

                padding-left:
                    13px;

                padding-right:
                    13px;
            }


            .anniversary-card h1 {

                font-size:
                    35px;
            }


            .anniversary-subtitle {

                font-size:
                    11px;
            }


            .love-reveal-box {

                min-height:
                    205px;
            }


            .love-reveal-text {

                font-size:
                    26px;
            }


            .future-dream,
            .memory-game-item,
            .promise-item {

                min-height:
                    82px;
            }

        }


        /* ==================================================
           LANDSCAPE MOBILE
        ================================================== */

        @media
        (max-height: 500px)
        and (orientation: landscape) {

            .anniversary-page {

                align-items:
                    flex-start;
            }


            .anniversary-card,
            .gratitude-card,
            .love-game-card,
            .future-card,
            .memories-card,
            .promise-card,
            .final-letter-card {

                margin-top:
                    12px;

                margin-bottom:
                    25px;
            }

        }


        /* ==================================================
           DESKTOP
        ================================================== */

        @media (min-width: 700px) {

            .anniversary-page {

                padding:
                    35px;
            }

        }


        /* ==================================================
           FINAL SOFT SHIMMER
        ================================================== */

        .anniversary-page::after {

            content:
                "";

            position:
                absolute;

            inset:
                0;

            pointer-events:
                none;

            background:

                linear-gradient(
                    115deg,
                    transparent 0%,
                    rgba(255,255,255,0.014) 45%,
                    transparent 55%
                );

            transform:
                translateX(-120%);

            animation:
                finalAnniversaryShimmer
                9s
                ease-in-out
                infinite;

            z-index:
                1;
        }


        @keyframes finalAnniversaryShimmer {

            0%,
            62% {

                transform:
                    translateX(-120%);
            }

            100% {

                transform:
                    translateX(120%);
            }

        }

    </style>


    <script>

        /*
            Make every button safe for
            normal mobile interaction.
        */

        document
            .querySelectorAll("button")
            .forEach(
                function (button) {

                    button.setAttribute(
                        "type",
                        "button"
                    );

                }
            );


        /*
            Small vibration on supported phones.
        */

        document
            .querySelectorAll(
                "button"
            )
            .forEach(
                function (button) {

                    button.addEventListener(
                        "click",
                        function () {

                            if (
                                navigator.vibrate
                            ) {

                                navigator.vibrate(
                                    12
                                );

                            }

                        },
                        {
                            passive:
                                true
                        }
                    );

                }
            );


        /*
            Start every new page
            from the top.
        */

        document
            .querySelectorAll(
                ".anniversary-page"
            )
            .forEach(
                function (page) {

                    page.addEventListener(
                        "transitionend",
                        function () {

                            if (
                                page.classList.contains(
                                    "active"
                                )
                            ) {

                                page.scrollTop =
                                    0;

                            }

                        }
                    );

                }
            );


        /*
            Keep website at top
            when first opened.
        */

        window.scrollTo(
            0,
            0
        );

    </script>


</main>

</body>

</html>
