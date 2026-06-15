<script>
    import './page.css';
    import heart from './love.png'
    import strawberry from './strawberry.png'
    import waffle from './waffle.png'
    import HeartText from './heart/HeartText.svelte';
    import gift from './gift-box.png'
</script>

<div class="head">
    <h1 class="text"><img src={heart} alt="heart" class = "white-icon">Happy Birthday<img src={heart} alt="heart" class = "white-icon"></h1>
    <HeartText cx={200} cy={150} scale={8} color="#ef4444" />
    <HeartText cx={250} cy={-340} scale={8} />
    <img src = {strawberry} class = "strawberry">
    <img src = {waffle} class="waffle">
    <img src={gift} class="gift">
    <h1 class="foot">I love you</h1>
    <h1 class="foot-blue">Happy birthday&lt;3</h1>
</div>
