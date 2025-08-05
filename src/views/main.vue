<template>
<div class="balance">
    <h1 class="stars">0.00</h1>
<div class="btn">
    <button class="with">
        <img class="proficon" src="../components/withdrawal.png">
        <p class="txtbtn">Withdrawal</p>
    </button>
    <RouterLink to="profile">
        <button class="profile">
            <img class="proficon" src="../components/user.png">
            <p class="txtbtn">Profile</p>
        </button>
    </RouterLink>
    <button class="add">
        <img class="proficon" src="../components/add.png">
        <p class="txtbtn">Add Boost</p>
    </button>
</div>
</div>
<div class="back">
    <p class="active">Active Boost</p>
    <div class="channel">
        <img style="border-radius: 25px; margin-top: 10px; margin-left: 10px;" width="50px" src="../components/cmd69.jpg">
        <p class="cht">$CMD69</p>
        <p class="boost">50<img class="boosticon" src="../components/Boost.PNG"></p>
    <a href="https://t.me/TETDRAIN?boost">
        <button class="boostbtn">Boost</button>
    </a>
    </div>
</div>
</template>