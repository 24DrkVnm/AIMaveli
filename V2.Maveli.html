<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>Maveli: Festival Grounds</title>
<style>
  html, body { margin: 0; padding: 0; background: #0b1b2b; font-family: system-ui, Segoe UI, Roboto, Arial, sans-serif; }
  #game { width: 100vw; height: 100vh; display: block; }
  .overlay {
    position: fixed; top: 10px; left: 50%; transform: translateX(-50%);
    background: rgba(0,0,0,0.35); color: #fff; padding: 8px 14px; border-radius: 10px;
    font-weight: 700; letter-spacing: 0.4px; box-shadow: 0 2px 12px rgba(0,0,0,0.35); z-index: 10;
  }
  .overlay small { font-weight: 500; opacity: 0.9; }
</style>
</head>
<body>
<div class="overlay" id="hud">
  Score: <span id="score">0</span> • Chain: <span id="chain">x1.0</span> • Dash: <span id="dash">Ready</span> • Tier: <span id="tier">1</span>
  <small> | WASD/Arrows move • Space dash • M toggles screen shake • V toggles zoom bursts</small>
</div>
<div id="game"></div>

<!-- Phaser 3 (CDN) -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/phaser/3.90.0/phaser.min.js"></script>

<script>
/* global Phaser, document */
(() => {
  const W = 1280, H = 720;

  // Problem archetypes with image keys
  const PROBLEMS = [
    { name: 'Minor Dispute', color: 0xffcc33, points: 10, lifespan: 6000, imageKey: 'dispute' },
    { name: 'Food Shortage', color: 0xff7a33, points: 30, lifespan: 4000, imageKey: 'food' },
    { name: 'Flood Crisis',  color: 0x3388ff, points: 60, lifespan: 2500, imageKey: 'flood' }
  ];

  // Difficulty and scoring
  const MIN_SPAWN_MS = 600;
  const MAX_SPAWN_MS = 2200;
  const TIER_INTERVAL = 90000; // 90s per festival tier
  const CHAIN_WINDOW = 3000;   // 3s to keep chain alive
  const TIMELY_THRESHOLD = 0.2;// 20% lifespan threshold bonus

  // Player movement
  const BASE_SPEED = 5.0;
  const DASH_SPEED = 16;
  const DASH_COOLDOWN = 1200;  // ms
  const DASH_TIME = 140;       // ms

  // World features
  const PROCESSION_INTERVAL = 18000; // ms between processions
  const PROCESSION_SPEED = 2.0;
  const MUD_SLOW = 0.6;
  const CROWD_FAST = 1.25;

  // Camera feel toggles
  let ENABLE_SHAKE = true;
  let ENABLE_ZOOMS = true;

  class MainScene extends Phaser.Scene {
    constructor() {
      super('main');
      this.keys = null;
      this.player = null;
      this.playerDir = new Phaser.Math.Vector2(0, 0);
      this.isDashing = false;
      this.dashCd = 0;
      this.dashTimeLeft = 0;

      this.score = 0;
      this.chainMult = 1.0;
      this.lastSolveTs = 0;

      this.tier = 1;
      this.startTs = 0;
      this.lastSpawnTs = 0;
      this.spawnMs = MAX_SPAWN_MS;

      this.problems = [];
      this.ui = {};

      this.problemLayer = null;
      this.fxLayer = null;

      this.speedZones = [];
      this.processions = [];

      this.solveEmitter = null;
      this.dashEmitter = null;

      this.compass = null;
    }

    preload() {
      // No external assets; generate textures at runtime
    }

    create() {
      console.log('Game initialized with width:', W, 'and height:', H);
      
      // World and camera
      this.cameras.main.setBackgroundColor('#0b1b2b');
      this.cameras.main.setBounds(-W*0.5, -H*0.5, W*2, H*2);
      this.matter.world.setBounds(-W*0.5, -H*0.5, W*2, H*2);

      // Layers
      this.bgLayer = this.add.layer();
      this.problemLayer = this.add.layer();
      this.fxLayer = this.add.layer();
      this.uiLayer = this.add.layer();

      // Input
      this.keys = this.input.keyboard.addKeys({
        up: 'W', down: 'S', left: 'A', right: 'D',
        up2: 'UP', down2: 'DOWN', left2: 'LEFT', right2: 'RIGHT',
        dash: 'SPACE', toggleShake: 'M', toggleZoom: 'V'
      });

      // Generate textures
      this.makeGeneratedTextures();

      // Background pookalam
      this.drawPookalam();

      // Player
      this.createPlayer();

      // Camera follow
      this.cameras.main.startFollow(this.player, true, 0.12, 0.12);

      // Particle emitters (UPDATED FOR PHASER 3.90+)
      this.solveEmitter = this.add.particles(0, 0, 'pt', {
        tint: [0xffffff, 0xfff1b3, 0xffcc33, 0x99d6ff],
        speed: { min: 40, max: 220 },
        scale: { start: 1.1, end: 0 },
        alpha: { start: 0.9, end: 0 },
        lifespan: { min: 250, max: 650 },
        emitting: false
      });
      this.fxLayer.add(this.solveEmitter);

      this.dashEmitter = this.add.particles(0, 0, 'pt', {
        tint: [0xffffff, 0xb3ffd9],
        speed: { min: 40, max: 120 },
        scale: { start: 0.6, end: 0 },
        alpha: { start: 0.9, end: 0 },
        lifespan: { min: 150, max: 300 },
        emitting: false
      });
      this.fxLayer.add(this.dashEmitter);

      // Speed zones
      this.createSpeedZones();

      // Compass HUD
      this.compass = this.add.image(0, 0, 'compass');
      this.compass.setScrollFactor(0);
      this.compass.setDepth(1000);
      this.uiLayer.add(this.compass);

      // Timers and difficulty
      this.startTs = this.time.now;
      this.lastSpawnTs = 0;
      this.time.addEvent({ delay: PROCESSION_INTERVAL, loop: true, callback: () => this.spawnProcession() });

      // Toggle keys
      this.input.keyboard.on('keydown-M', () => { ENABLE_SHAKE = !ENABLE_SHAKE; });
      this.input.keyboard.on('keydown-V', () => { ENABLE_ZOOMS = !ENABLE_ZOOMS; });
    }

    makeGeneratedTextures() {
      // Particle dot
      this.make.graphics({ x: 0, y: 0, add: false })
        .fillStyle(0xffffff, 1).fillCircle(8, 8, 8).generateTexture('pt', 16, 16);

      // King Mahabali (Maveli) texture - Enhanced with traditional features
      const g = this.make.graphics({ x: 0, y: 0, add: false });
      const R = 24;
      
      // Body (royal robes)
      g.fillStyle(0x8B4513, 1).fillCircle(R, R, R-2);
      
      // Face (lighter brown)
      g.fillStyle(0xD2691E, 1).fillCircle(R, R-2, R-8);
      
      // Crown (golden)
      g.fillStyle(0xFFD700, 1);
      g.fillTriangle(R-14, R-18, R+14, R-18, R, R-6);
      // Crown jewels
      g.fillStyle(0xFF0000, 1).fillCircle(R-8, R-16, 2);
      g.fillStyle(0x0000FF, 1).fillCircle(R+8, R-16, 2);
      g.fillStyle(0x00FF00, 1).fillCircle(R, R-16, 2);
      
      // Mustache (traditional Kerala king style)
      g.fillStyle(0x000000, 1);
      g.fillEllipse(R-6, R+2, 8, 3);
      g.fillEllipse(R+6, R+2, 8, 3);
      
      // Royal chest ornament
      g.fillStyle(0xFFD700, 1).fillCircle(R, R+8, 4);
      
      g.generateTexture('player', R*2, R*2);

      // Problem textures with themed imagery
      
      // Minor Dispute - Two people arguing
      const gDispute = this.make.graphics({ x: 0, y: 0, add: false });
      gDispute.fillStyle(0xffcc33, 1).fillCircle(24, 24, 20);
      gDispute.fillStyle(0x000000, 1);
      // Two angry faces
      gDispute.fillCircle(16, 20, 8);
      gDispute.fillCircle(32, 20, 8);
      // Angry eyebrows
      gDispute.lineStyle(3, 0xff0000, 1);
      gDispute.beginPath();
      gDispute.moveTo(12, 16);
      gDispute.lineTo(20, 18);
      gDispute.moveTo(28, 18);
      gDispute.lineTo(36, 16);
      gDispute.strokePath();
      // Exclamation marks
      gDispute.fillStyle(0xff0000, 1);
      gDispute.fillRect(10, 10, 2, 8);
      gDispute.fillRect(36, 10, 2, 8);
      gDispute.fillRect(10, 19, 2, 2);
      gDispute.fillRect(36, 19, 2, 2);
      gDispute.generateTexture('dispute', 48, 48);

      // Food Shortage - Empty pot/bowl
      const gFood = this.make.graphics({ x: 0, y: 0, add: false });
      gFood.fillStyle(0xff7a33, 1).fillCircle(24, 24, 20);
      // Empty pot
      gFood.lineStyle(4, 0x654321, 1);
      gFood.strokeEllipse(24, 28, 16, 12);
      gFood.strokeRect(18, 18, 12, 12);
      // Crack in pot (showing shortage)
      gFood.lineStyle(2, 0x000000, 1);
      gFood.beginPath();
      gFood.moveTo(20, 15);
      gFood.lineTo(22, 25);
      gFood.lineTo(18, 30);
      gFood.strokePath();
      // "Empty" symbol
      gFood.fillStyle(0x000000, 1);
      gFood.fillRect(30, 15, 8, 2);
      gFood.generateTexture('food', 48, 48);

      // Flood Crisis - Water waves and house
      const gFlood = this.make.graphics({ x: 0, y: 0, add: false });
      gFlood.fillStyle(0x3388ff, 1).fillCircle(24, 24, 20);
      // House being flooded
      gFlood.fillStyle(0x8B4513, 1);
      gFlood.fillRect(16, 16, 16, 12);
      gFlood.fillTriangle(16, 16, 32, 16, 24, 8);
      // Water waves
      gFlood.fillStyle(0x0066cc, 1);
      for (let i = 0; i < 4; i++) {
        gFlood.fillEllipse(12 + i*6, 30 + Math.sin(i) * 2, 6, 3);
      }
      // Rain drops
      gFlood.fillStyle(0x87ceeb, 1);
      for (let i = 0; i < 6; i++) {
        gFlood.fillEllipse(8 + i*6, 6 + (i%2)*4, 2, 4);
      }
      gFlood.generateTexture('flood', 48, 48);

      // Problem base circle (background)
      const gp = this.make.graphics({ x: 0, y: 0, add: false });
      gp.fillStyle(0xffffff, 0.3).fillCircle(24, 24, 26);
      gp.lineStyle(3, 0xffffff, 0.8).strokeCircle(24, 24, 26);
      gp.generateTexture('problemBase', 52, 52);

      // Enhanced compass arrow (traditional Kerala design)
      const gc = this.make.graphics({ x: 0, y: 0, add: false });
      gc.fillStyle(0xFFD700, 1);
      gc.fillTriangle(0, 20, 16, 0, 32, 20);
      // Decorative elements
      gc.fillStyle(0xFF6B35, 1);
      gc.fillTriangle(6, 16, 16, 4, 26, 16);
      gc.generateTexture('compass', 32, 22);

      // Festival procession elements
      const gProc = this.make.graphics({ x: 0, y: 0, add: false });
      gProc.fillStyle(0xffe066, 0.8);
      // Main procession body
      gProc.fillRect(0, 0, 200, 24);
      // Decorative elements (elephants, drummers represented as shapes)
      gProc.fillStyle(0x8B4513, 1);
      for (let i = 0; i < 10; i++) {
        gProc.fillCircle(20 + i*18, 12, 8);
      }
      // Traditional patterns
      gProc.fillStyle(0xFFD700, 1);
      for (let i = 0; i < 20; i++) {
        gProc.fillRect(i*10, 4, 6, 4);
        gProc.fillRect(i*10, 16, 6, 4);
      }
      gProc.generateTexture('procession', 200, 24);
    }

    drawPookalam() {
      const rt = this.add.renderTexture(0, 0, W*2, H*2).setOrigin(0.5, 0.5);
      this.bgLayer.add(rt);
      const g = this.add.graphics().setVisible(false);

      const cx = 0, cy = 0;
      
      // Enhanced pookalam with more traditional colors
      const rings = [
        { r: 340, c: 0x1a237e },  // Deep indigo
        { r: 300, c: 0x283593 },  // Indigo
        { r: 260, c: 0x3949ab },  // Medium indigo
        { r: 220, c: 0x5e35b1 },  // Deep purple
        { r: 180, c: 0x7e57c2 },  // Medium purple
        { r: 140, c: 0x9c27b0 },  // Purple
        { r: 100, c: 0xad1457 }   // Pink
      ];
      
      rings.forEach(r => {
        g.clear();
        g.fillStyle(r.c, 1);
        g.fillCircle(W, H, r.r);
        rt.draw(g, cx - W, cy - H);
      });

      // Enhanced petals with multiple layers
      const petalLayers = [
        { count: 16, radius: 210, color: 0xffcc33, alpha: 0.25 },
        { count: 12, radius: 160, color: 0xff6b35, alpha: 0.3 },
        { count: 8, radius: 120, color: 0xf44336, alpha: 0.35 }
      ];

      petalLayers.forEach(layer => {
        for (let i = 0; i < layer.count; i++) {
          const ang = (i / layer.count) * Math.PI * 2;
          const px = cx + Math.cos(ang) * layer.radius;
          const py = cy + Math.sin(ang) * layer.radius;
          const pet = this.add.graphics().setVisible(false);
          pet.fillStyle(layer.color, layer.alpha);
          pet.beginPath();
          pet.moveTo(W, H);
          pet.arc(W, H, layer.radius + 20, ang - 0.1, ang + 0.1);
          pet.closePath();
          pet.fillPath();
          rt.draw(pet, px - W, py - H);
          pet.destroy();
        }
      });

      g.destroy();
    }

    createPlayer() {
      // Use Matter sprite with circular body
      const spr = this.matter.add.sprite(0, 0, 'player', undefined, {
        frictionAir: 0.12, friction: 0, frictionStatic: 0, restitution: 0.2
      });
      spr.setCircle(24);
      spr.setFixedRotation();
      spr.setDepth(10);
      this.player = spr;
    }

    createSpeedZones() {
      // Enhanced speed zones with better visuals
      
      // Mud patches (slow) - Temple pond areas
      this.speedZones.push({ type: 'mud', rect: new Phaser.Geom.Rectangle(-320, -80, 260, 180) });
      this.speedZones.push({ type: 'mud', rect: new Phaser.Geom.Rectangle(180, -260, 320, 160) });
      
      // Crowd lanes (fast) - Festival procession routes
      this.speedZones.push({ type: 'crowd', rect: new Phaser.Geom.Rectangle(-180, 220, 540, 80) });

      // Visualize zones with themed graphics
      const g = this.add.graphics();
      g.setDepth(-1);
      
      this.speedZones.forEach(z => {
        if (z.type === 'mud') {
          // Temple pond/muddy area
          g.fillStyle(0x2a2a2a, 0.3);
          g.fillRect(z.rect.x, z.rect.y, z.rect.width, z.rect.height);
          // Water ripples
          g.lineStyle(2, 0x4a6741, 0.5);
          for (let i = 0; i < 5; i++) {
            g.strokeEllipse(z.rect.x + z.rect.width/2, z.rect.y + z.rect.height/2, 
                          i*40, i*20);
          }
        } else {
          // Festival crowd area
          g.fillStyle(0x66ffaa, 0.15);
          g.fillRect(z.rect.x, z.rect.y, z.rect.width, z.rect.height);
          // Crowd movement indicators
          g.fillStyle(0xffd700, 0.3);
          for (let i = 0; i < 10; i++) {
            g.fillCircle(z.rect.x + (i+1) * z.rect.width/11, 
                        z.rect.y + z.rect.height/2, 6);
          }
        }
      });
      this.bgLayer.add(g);
    }

    spawnProcession() {
      // Enhanced procession with themed visuals
      const y = Phaser.Math.Between(-H, H);
      const width = W * 1.8;
      const height = 32;
      const x = -W * 1.0;

      // Use the themed procession texture
      const spr = this.matter.add.sprite(x, y, 'procession', undefined, { isStatic: true });
      spr.setIgnoreGravity(true);
      spr.setAlpha(0.9);
      spr.setScale(width/200, height/24);
      this.processions.push(spr);

      // Animate across with slight bobbing motion
      this.tweens.add({
        targets: spr,
        x: W * 1.0,
        y: y + Math.sin(this.time.now * 0.001) * 10,
        duration: (width + W * 2) / PROCESSION_SPEED * 12,
        ease: 'Linear',
        onComplete: () => {
          spr.destroy();
          this.processions = this.processions.filter(p => p !== spr);
        }
      });

      // Add subtle floating motion
      this.tweens.add({
        targets: spr,
        y: y - 5,
        duration: 2000,
        yoyo: true,
        repeat: -1,
        ease: 'Sine.easeInOut'
      });
    }

    getSpeedMultiplierAt(x, y) {
      let mult = 1.0;
      for (const z of this.speedZones) {
        if (Phaser.Geom.Rectangle.Contains(z.rect, x, y)) {
          mult *= (z.type === 'mud') ? MUD_SLOW : CROWD_FAST;
        }
      }
      return mult;
    }

    update(time, delta) {
      // Update tier
      const elapsed = time - this.startTs;
      const targetTier = Math.max(1, Math.floor(elapsed / TIER_INTERVAL) + 1);
      if (targetTier !== this.tier) {
        this.tier = targetTier;
        if (ENABLE_ZOOMS) {
          this.cameras.main.zoomTo(1.05, 220);
          this.time.delayedCall(240, () => this.cameras.main.zoomTo(1.0, 260));
        }
      }

      // Movement
      this.updateInputDir();
      const mult = this.getSpeedMultiplierAt(this.player.x, this.player.y);
      const speed = (this.isDashing ? DASH_SPEED : BASE_SPEED) * mult;

      // Smooth velocity set (Matter)
      const vx = this.playerDir.x * speed;
      const vy = this.playerDir.y * speed;
      this.player.setVelocity(vx, vy);

      // Add subtle walking animation
      if (this.playerDir.lengthSq() > 0) {
        const walkScale = 1 + Math.sin(time * 0.01) * 0.05;
        this.player.setScale(walkScale);
      }

      // Dash logic
      if (this.dashCd > 0) this.dashCd -= delta;
      if (this.isDashing) {
        this.dashTimeLeft -= delta;
        if (this.dashTimeLeft <= 0) this.isDashing = false;
      }
      if (Phaser.Input.Keyboard.JustDown(this.keys.dash) && this.dashCd <= 0 && (this.playerDir.lengthSq() > 0)) {
        this.isDashing = true;
        this.dashTimeLeft = DASH_TIME;
        this.dashCd = DASH_COOLDOWN;
        const dashVec = this.playerDir.clone().scale(DASH_SPEED * 1.5);
        this.player.setVelocity(dashVec.x, dashVec.y);
        this.dashEmitter.emitParticleAt(this.player.x, this.player.y, 15);
        if (ENABLE_SHAKE) this.cameras.main.shake(110, 0.0025);
        if (ENABLE_ZOOMS) { this.cameras.main.zoomTo(1.04, 100); this.time.delayedCall(120, () => this.cameras.main.zoomTo(1.0, 140)); }
      }

      // Spawn problems with increasing intensity and decreasing lifespan
      this.updateSpawns(time);

      // Update problems, rings, and check solves
      this.updateProblems(time);

      // Handle collisions with processions (soft knockback)
      for (const proc of this.processions) {
        const dx = this.player.x - proc.x;
        const dy = this.player.y - proc.y;
        if (Math.abs(dy) < 40 && Math.abs(dx) < (W * 0.9)) {
          // In the lane; apply a nudge
          this.player.applyForce({ x: 0.0008 * Math.sign(dx), y: 0 });
        }
      }

      // Update UI and HUD
      this.updateHUD();
      this.updateCompass();
    }

    updateInputDir() {
      const up = this.keys.up.isDown || this.keys.up2.isDown;
      const down = this.keys.down.isDown || this.keys.down2.isDown;
      const left = this.keys.left.isDown || this.keys.left2.isDown;
      const right = this.keys.right.isDown || this.keys.right2.isDown;

      this.playerDir.set(0, 0);
      if (up) this.playerDir.y -= 1;
      if (down) this.playerDir.y += 1;
      if (left) this.playerDir.x -= 1;
      if (right) this.playerDir.x += 1;
      if (this.playerDir.lengthSq() > 0) this.playerDir.normalize();
    }

    updateSpawns(time) {
      // Adjust spawn rate based on elapsed time and tier
      const t = (time - this.startTs) / 1000;
      const target = Phaser.Math.Linear(MAX_SPAWN_MS, MIN_SPAWN_MS, Phaser.Math.Clamp(t / 120, 0, 1));
      this.spawnMs = target * (1 - (this.tier - 1) * 0.08);

      if (time - this.lastSpawnTs >= this.spawnMs) {
        this.lastSpawnTs = time;
        this.spawnProblem(time);
      }
    }

    pickProblemType() {
      // Weight by inverse lifespan so short-lived high-value are rarer
      const weights = PROBLEMS.map(p => 1 / p.lifespan);
      const sum = weights.reduce((a,b) => a + b, 0);
      let r = Math.random() * sum;
      for (let i = 0; i < PROBLEMS.length; i++) {
        r -= weights[i];
        if (r <= 0) return PROBLEMS[i];
      }
      return PROBLEMS[0];
    }

    spawnProblem(time) {
      const type = this.pickProblemType();
      // Lifespan shrinks with tiers, but clamp
      const life = Math.max(type.lifespan * (1 - (this.tier - 1) * 0.06), 900);

      // Random position away from player
      let x, y, tries = 0;
      do {
        x = Phaser.Math.Between(-W, W);
        y = Phaser.Math.Between(-H, H);
        tries++;
      } while (Phaser.Math.Distance.Between(x, y, this.player.x, this.player.y) < 180 && tries < 8);

      // Visual base (background circle)
      const baseCircle = this.add.image(x, y, 'problemBase');
      baseCircle.setTint(type.color);
      baseCircle.setDepth(2);
      baseCircle.setAlpha(0.8);
      this.problemLayer.add(baseCircle);

      // Main problem image (themed sprite)
      const problemSprite = this.add.image(x, y, type.imageKey);
      problemSprite.setDepth(3);
      problemSprite.setScale(0.8);
      this.problemLayer.add(problemSprite);

      // Ring graphics for urgency
      const ring = this.add.graphics();
      ring.setDepth(4);
      this.problemLayer.add(ring);

      const p = {
        x, y, birth: time, life,
        baseCircle, problemSprite, ring,
        type, radius: 26,
        solved: false
      };
      this.problems.push(p);

      // Add spawn animation
      this.tweens.add({
        targets: [baseCircle, problemSprite],
        scaleX: { from: 0, to: problemSprite.scaleX },
        scaleY: { from: 0, to: problemSprite.scaleY },
        alpha: { from: 0, to: 1 },
        duration: 300,
        ease: 'Back.easeOut'
      });
    }

    updateProblems(time) {
      const px = this.player.x, py = this.player.y;

      for (let i = this.problems.length - 1; i >= 0; i--) {
        const p = this.problems[i];
        const age = time - p.birth;
        const left = Math.max(0, p.life - age);
        const ratio = Phaser.Math.Clamp(left / p.life, 0, 1);

        // Draw urgency ring
        p.ring.clear();
        const ringColor = Phaser.Display.Color.Interpolate.ColorWithColor(
          Phaser.Display.Color.ValueToColor(0x77ff77), // safe
          Phaser.Display.Color.ValueToColor(0xff4d4d), // urgent
          100, 100 - Math.floor(ratio * 100)
        );
        const col = Phaser.Display.Color.GetColor(ringColor.r, ringColor.g, ringColor.b);
        p.ring.lineStyle(6, col, 1);
        p.ring.beginPath();
        p.ring.arc(p.x, p.y, p.radius + 12, -Math.PI / 2, -Math.PI / 2 + ratio * Math.PI * 2);
        p.ring.strokePath();

        // Pulse scale and animation as it gets urgent
        const urgency = 1 - ratio;
        const scl = 0.8 + urgency * 0.3;
        const pulse = 1 + Math.sin(time * 0.01 * (1 + urgency * 3)) * urgency * 0.1;
        
        p.problemSprite.setScale(scl * pulse);
        p.baseCircle.setScale((scl * pulse) * 1.2);
        
        // Color intensity based on urgency
        p.problemSprite.setAlpha(0.8 + urgency * 0.2);

        // Expire
        if (age >= p.life) {
          p.baseCircle.destroy();
          p.problemSprite.destroy();
          p.ring.destroy();
          this.problems.splice(i, 1);
          continue;
        }

        // Check solve
        const d = Phaser.Math.Distance.Between(px, py, p.x, p.y);
        if (d <= (p.radius + 28)) {
          this.handleSolve(p, ratio);
          p.baseCircle.destroy();
          p.problemSprite.destroy();
          p.ring.destroy();
          this.problems.splice(i, 1);
        }
      }
    }

    handleSolve(p, ratioLeft) {
      const now = this.time.now;

      // Chain update
      if (now - this.lastSolveTs <= CHAIN_WINDOW) {
        this.chainMult = Math.min(5.0, this.chainMult + 0.25);
      } else {
        this.chainMult = 1.0;
      }
      this.lastSolveTs = now;

      // Timely bonus if within last 20%
      const timely = (ratioLeft <= TIMELY_THRESHOLD) ? 1.5 : 1.0;

      // Score
      const gained = Math.round(p.type.points * this.chainMult * timely);
      this.score += gained;

      // Enhanced FX
      this.solveEmitter.emitParticleAt(p.x, p.y, 30);
      if (ENABLE_SHAKE) this.cameras.main.shake(120, timely > 1 ? 0.004 : 0.002);
      if (ENABLE_ZOOMS) {
        const z = timely > 1 ? 1.07 : 1.04;
        this.cameras.main.zoomTo(z, 120);
        this.time.delayedCall(140, () => this.cameras.main.zoomTo(1.0, 180));
      }
      // Hit-pause micro-stutter
      this.time.timeScale = 0.88;
      this.time.delayedCall(60, () => (this.time.timeScale = 1));

      // Enhanced floating score text
      const scoreColor = timely > 1 ? '#ffff00' : '#ffffff';
      const scoreText = timely > 1 ? `+${gained} TIMELY!` : `+${gained}`;
      const t = this.add.text(p.x, p.y - 40, scoreText, { 
        fontSize: '18px', 
        fontStyle: 'bold', 
        color: scoreColor,
        stroke: '#000000',
        strokeThickness: 2
      });
      this.fxLayer.add(t);
      this.tweens.add({ 
        targets: t, 
        y: p.y - 80, 
        alpha: 0, 
        scale: { from: 1, to: 1.5 },
        duration: 800, 
        ease: 'Power2',
        onComplete: () => t.destroy() 
      });
    }

    updateHUD() {
      const hudScore = document.getElementById('score');
      const hudChain = document.getElementById('chain');
      const hudDash = document.getElementById('dash');
      const hudTier = document.getElementById('tier');

      if (hudScore) hudScore.textContent = this.score.toString();
      if (hudChain) hudChain.textContent = `x${this.chainMult.toFixed(1)}`;
      if (hudDash) hudDash.textContent = (this.dashCd <= 0) ? 'Ready' : `${Math.ceil(this.dashCd / 100)}%`;
      if (hudTier) hudTier.textContent = this.tier.toString();
    }

    updateCompass() {
      // Point to highest-value active problem
      if (this.problems.length === 0) {
        this.compass.setVisible(false);
        return;
      }
      this.compass.setVisible(true);

      let target = null, best = -Infinity;
      for (const p of this.problems) {
        const age = this.time.now - p.birth;
        const urgency = age / p.life;
        const value = p.type.points * (1 + urgency); // Factor in urgency
        if (value > best) { best = value; target = p; }
      }

      if (!target) {
        this.compass.setVisible(false);
        return;
      }

      const cam = this.cameras.main;
      const viewX = cam.scrollX;
      const viewY = cam.scrollY;
      const centerX = viewX + cam.width * 0.5;
      const centerY = viewY + cam.height * 0.5;

      const ang = Phaser.Math.Angle.Between(centerX, centerY, target.x, target.y);
      const radius = Math.min(cam.width, cam.height) * 0.42;
      const cx = cam.width * 0.5 + Math.cos(ang) * radius;
      const cy = cam.height * 0.5 + Math.sin(ang) * radius;

      this.compass.x = cx;
      this.compass.y = cy;
      this.compass.rotation = ang + Math.PI * 0.5;
      
      // Pulse based on target urgency
      const age = this.time.now - target.birth;
      const urgency = age / target.life;
      const pulse = 1 + Math.sin(this.time.now * 0.01) * urgency * 0.2;
      this.compass.setScale(pulse);
      this.compass.setAlpha(0.8 + urgency * 0.2);
    }
  }

  const config = {
    type: Phaser.AUTO,
    width: W,
    height: H,
    parent: 'game',
    backgroundColor: '#0b1b2b',
    physics: {
      default: 'matter',
      matter: { gravity: { y: 0 }, enableSleeping: false }
    },
    scene: [MainScene]
  };

  new Phaser.Game(config);
})();
</script>
</body>
</html>
