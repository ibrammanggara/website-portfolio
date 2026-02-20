<template>
  <v-app theme="dark" class="portfolio-app">

    <!-- ═══════ LOADER ═══════ -->
    <Transition name="loader-fade">
      <div v-if="loading" class="loader-overlay">
        <div class="loader-body">
          <div class="loader-icon-wrap">
            <v-icon size="52" color="white">mdi-cloud-outline</v-icon>
          </div>
          <div class="loader-dots">
            <span v-for="i in 3" :key="i" class="ldot" />
          </div>
          <p class="loader-label">Initializing Cloud...</p>
        </div>
      </div>
    </Transition>

    <!-- ═══════ NIGHT BACKGROUND ═══════ -->
    <div class="night-bg" aria-hidden="true">
      <canvas ref="starsRef" class="stars-layer" />
      <div class="orb-1" /><div class="orb-2" /><div class="orb-3" />
      <div ref="cloud1" class="ncloud nc1">
        <svg viewBox="0 0 220 90"><ellipse cx="110" cy="65" rx="100" ry="26" fill="rgba(80,140,220,0.07)"/><ellipse cx="80" cy="46" rx="55" ry="35" fill="rgba(80,140,220,0.06)"/><ellipse cx="140" cy="42" rx="50" ry="32" fill="rgba(80,140,220,0.05)"/></svg>
      </div>
      <div ref="cloud2" class="ncloud nc2">
        <svg viewBox="0 0 280 100"><ellipse cx="140" cy="74" rx="130" ry="28" fill="rgba(60,120,200,0.06)"/><ellipse cx="100" cy="52" rx="65" ry="38" fill="rgba(60,120,200,0.05)"/><ellipse cx="175" cy="48" rx="60" ry="36" fill="rgba(60,120,200,0.04)"/></svg>
      </div>
      <div ref="cloud3" class="ncloud nc3">
        <svg viewBox="0 0 160 75"><ellipse cx="80" cy="54" rx="72" ry="22" fill="rgba(50,110,190,0.05)"/><ellipse cx="58" cy="38" rx="40" ry="27" fill="rgba(50,110,190,0.04)"/></svg>
      </div>
    </div>

    <!-- SCROLL PROGRESS -->
    <div class="scroll-progress" :style="{ width: scrollPct + '%' }" />

    <!-- ═══════ NAVBAR ═══════ -->
    <v-app-bar flat height="66" class="nb" :class="{ 'nb-scrolled': scrolled }">
      <v-container class="d-flex align-center" style="max-width:1200px">
        <div class="brand">
          <div class="brand-ico"><v-icon size="17" color="white">mdi-cloud-sync</v-icon></div>
          <span class="brand-name">Ibram.dev</span>
        </div>
        <v-spacer />
        <div class="d-none d-md-flex align-center ga-1">
          <button
            v-for="l in nav" :key="l.id"
            class="npill" :class="{ 'npill-active': active === l.id }"
            @click="goto(l.id)"
          >{{ l.label }}</button>
        </div>
        <v-btn class="d-flex d-md-none" icon variant="text" @click="drawer = !drawer">
          <v-icon color="white">{{ drawer ? 'mdi-close' : 'mdi-menu' }}</v-icon>
        </v-btn>
      </v-container>
    </v-app-bar>

    <v-navigation-drawer v-model="drawer" location="right" temporary class="mob-drawer">
      <v-list class="pa-4">
        <v-list-item
          v-for="l in nav" :key="l.id" :title="l.label" :prepend-icon="l.icon"
          rounded="lg" class="mob-item mb-1"
          @click="goto(l.id); drawer = false"
        />
      </v-list>
    </v-navigation-drawer>

    <!-- ═══════ CONTENT ═══════ -->
    <v-main class="pmain">
      <v-container class="py-10 px-4" style="max-width:1200px">

        <!-- HERO -->
        <section id="hero" class="mb-8">
          <div class="hcard gc">

            <!-- grid shimmer lines -->
            <div class="hgrid" aria-hidden="true">
              <span v-for="n in 8" :key="n" class="hline" />
            </div>
            <div class="hcorner" />

            <div class="hinner">
              <!-- avatar -->
              <div class="havatar-wrap">
                <div class="havatar">
                  <v-icon size="36" color="white">mdi-cloud-arrow-up-outline</v-icon>
                </div>
                <div class="hring r1" /><div class="hring r2" />
              </div>

              <!-- text -->
              <div class="htxt">
                <div class="eyebrow"><span class="edot" />Available for work</div>
                <h1 class="hname">Ibram<br>Manggara</h1>
                <div class="hrole">
                  <span class="rbadge"><v-icon size="13" class="me-1">mdi-cloud-check</v-icon>Cloud / DevOps Engineer</span>
                </div>
                <p class="hdesc">Crafting scalable cloud infrastructure with AWS, Kubernetes, and modern DevOps practices. Turning complex systems into elegant, reliable pipelines.</p>
              </div>

              <!-- buttons -->
              <div class="hbtns">
                <button class="btn-prim"><v-icon size="16" class="me-2">mdi-github</v-icon>View GitHub</button>
                <button class="btn-ghost" @click="goto('contact')"><v-icon size="16" class="me-2">mdi-email-outline</v-icon>Get In Touch</button>
              </div>
            </div>

            <!-- stats -->
            <div class="hstats">
              <div v-for="s in stats" :key="s.label" class="hstat">
                <div class="hstat-val">{{ s.value }}</div>
                <div class="hstat-lbl">{{ s.label }}</div>
              </div>
            </div>
          </div>
        </section>

        <v-row>
          <!-- SIDEBAR -->
          <v-col cols="12" md="3">
            <div ref="sidebarEl" class="side-sticky">

              <div class="scard gc-sm mb-4">
                <div class="savatar"><v-icon size="25" color="white">mdi-account</v-icon></div>
                <div class="text-center">
                  <div class="sname">Ibram Manggara</div>
                  <div class="srole">Cloud / DevOps Engineer</div>
                  <div class="sloc"><v-icon size="12" class="me-1">mdi-map-marker-outline</v-icon>Indonesia</div>
                </div>
              </div>

              <div class="scard gc-sm mb-4">
                <div class="snav-lbl">Navigation</div>
                <nav>
                  <button
                    v-for="l in nav" :key="l.id"
                    class="snav-item" :class="{ 'snav-active': active === l.id }"
                    @click="goto(l.id)"
                  >
                    <v-icon size="14" class="me-2">{{ l.icon }}</v-icon>
                    {{ l.label }}
                    <v-icon size="13" class="ms-auto sarrow">mdi-chevron-right</v-icon>
                  </button>
                </nav>
              </div>

              <div class="scard gc-sm avail-card">
                <div class="apulse" />
                <div>
                  <div class="atitle">Open to opportunities</div>
                  <div class="asub">Full-time / Freelance</div>
                </div>
              </div>

            </div>
          </v-col>

          <!-- SECTIONS -->
          <v-col cols="12" md="9">

            <!-- ABOUT -->
            <section id="about" class="csec gsec">
              <div class="ccard gc">
                <div class="chip mb-2"><v-icon size="12" class="me-1">mdi-information-outline</v-icon>About</div>
                <h2 class="ctitle">Who am I?</h2>
                <p class="cbody">I'm a cloud-obsessed engineer living at the intersection of infrastructure and automation. Specializing in AWS architecture, container orchestration, and CI/CD pipeline design. I believe in infrastructure-as-code, zero-downtime deployments, and systems that scale gracefully under pressure — built right the first time.</p>
                <div class="tags mt-4">
                  <span v-for="t in aboutTags" :key="t" class="tag">{{ t }}</span>
                </div>
              </div>
            </section>

            <!-- SKILLS -->
            <section id="skills" class="csec gsec">
              <div class="ccard gc">
                <div class="chip mb-2"><v-icon size="12" class="me-1">mdi-layers-outline</v-icon>Stack</div>
                <h2 class="ctitle">Cloud Stack</h2>
                <div class="sk-grid">
                  <div v-for="sk in skills" :key="sk.name" class="sk-tile gsk">
                    <div class="sk-top">
                      <div class="sk-ico"><v-icon size="19" color="white">{{ sk.icon }}</v-icon></div>
                      <div>
                        <div class="sk-name">{{ sk.name }}</div>
                        <div class="sk-lv">{{ sk.level }}</div>
                      </div>
                    </div>
                    <div class="sk-track"><div class="sk-bar" :data-pct="sk.pct" /></div>
                  </div>
                </div>
              </div>
            </section>

            <!-- EXPERIENCE -->
            <section id="experience" class="csec gsec">
              <div class="ccard gc">
                <div class="chip mb-2"><v-icon size="12" class="me-1">mdi-briefcase-outline</v-icon>Experience</div>
                <h2 class="ctitle">Work History</h2>
                <div class="tl">
                  <div v-for="(ex, i) in exps" :key="ex.title" class="tl-item" :class="{ 'tl-last': i === exps.length-1 }">
                    <div class="tl-dot"><v-icon size="12" color="white">mdi-briefcase</v-icon></div>
                    <div class="tl-body">
                      <div class="tl-head">
                        <div><div class="tl-role">{{ ex.title }}</div><div class="tl-co">{{ ex.company }}</div></div>
                        <div class="tl-yr">{{ ex.period }}</div>
                      </div>
                      <p class="tl-desc">{{ ex.desc }}</p>
                      <div class="tl-tags"><span v-for="t in ex.tags" :key="t" class="tl-tag">{{ t }}</span></div>
                    </div>
                  </div>
                </div>
              </div>
            </section>

            <!-- PROJECTS -->
            <section id="projects" class="csec gsec">
              <div class="ccard gc">
                <div class="chip mb-2"><v-icon size="12" class="me-1">mdi-code-braces</v-icon>Projects</div>
                <h2 class="ctitle">Featured Projects</h2>
                <v-row>
                  <v-col v-for="p in projects" :key="p.title" cols="12" sm="6">
                    <div class="ptile">
                      <div class="phead">
                        <div class="pico"><v-icon size="18" color="white">{{ p.icon }}</v-icon></div>
                        <v-icon size="14" class="parr">mdi-arrow-top-right</v-icon>
                      </div>
                      <div class="ptitle">{{ p.title }}</div>
                      <div class="pdesc">{{ p.desc }}</div>
                      <div class="ptags"><span v-for="t in p.tags" :key="t" class="ptag">{{ t }}</span></div>
                    </div>
                  </v-col>
                </v-row>
              </div>
            </section>

            <!-- CONTACT -->
            <section id="contact" class="csec gsec">
              <div class="ccard gc contact-wrap">
                <div class="cglow" />
                <div class="chip mb-2"><v-icon size="12" class="me-1">mdi-email-outline</v-icon>Contact</div>
                <h2 class="ctitle">Let's Connect</h2>
                <p class="cbody mb-6">Whether it's a cloud project, DevOps challenge, or just want to say hi — my inbox is open.</p>
                <div class="cgrid">
                  <a v-for="c in contacts" :key="c.label" :href="c.href" class="ctile" target="_blank" rel="noopener">
                    <div class="cico" :style="{ background: c.color }"><v-icon size="18" color="white">{{ c.icon }}</v-icon></div>
                    <div>
                      <div class="cplat">{{ c.label }}</div>
                      <div class="chandle">{{ c.handle }}</div>
                    </div>
                    <v-icon size="14" class="carr ms-auto">mdi-arrow-top-right</v-icon>
                  </a>
                </div>
              </div>
            </section>

          </v-col>
        </v-row>
      </v-container>
    </v-main>
  </v-app>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const nav = [
  { id:'about',      label:'About',      icon:'mdi-account-outline' },
  { id:'skills',     label:'Skills',     icon:'mdi-layers-outline' },
  { id:'experience', label:'Experience', icon:'mdi-briefcase-outline' },
  { id:'projects',   label:'Projects',   icon:'mdi-code-braces' },
  { id:'contact',    label:'Contact',    icon:'mdi-email-outline' },
]
const stats   = [
  { value:'3+', label:'Years Experience' }, { value:'12+', label:'Projects Shipped' },
  { value:'99%', label:'Uptime Target' },   { value:'5+', label:'Cloud Certs' },
]
const aboutTags = ['AWS Certified','IaC','GitOps','SRE','Zero Downtime','Observability']
const skills = [
  { name:'AWS',            icon:'mdi-cloud',           level:'Advanced',     pct:88 },
  { name:'Kubernetes',     icon:'mdi-hexagon-outline',  level:'Advanced',     pct:82 },
  { name:'Docker',         icon:'mdi-docker',           level:'Expert',       pct:92 },
  { name:'Terraform',      icon:'mdi-code-json',        level:'Advanced',     pct:78 },
  { name:'GitHub Actions', icon:'mdi-github',           level:'Advanced',     pct:85 },
  { name:'Linux',          icon:'mdi-linux',            level:'Expert',       pct:90 },
  { name:'Nginx',          icon:'mdi-server',           level:'Intermediate', pct:74 },
  { name:'CI/CD',          icon:'mdi-arrow-decision',   level:'Advanced',     pct:86 },
]
const exps = [
  { title:'Cloud Engineer', company:'Cloud Lab — Personal Project', period:'2023 – Present',
    desc:'Architected multi-AZ AWS infrastructure, self-managed Kubernetes cluster, and end-to-end CI/CD pipelines with automated rollback.',
    tags:['AWS','K8s','Terraform','ArgoCD'] },
  { title:'DevOps Practice', company:'Freelance / Open Source', period:'2022 – 2023',
    desc:'Built containerized apps, Linux automation scripts, Nginx reverse proxy setups, and GitHub Actions workflows.',
    tags:['Docker','Linux','Nginx','GitHub Actions'] },
]
const projects = [
  { title:'AWS EC2 Production',    desc:'Nginx reverse proxy with SSL automation via Certbot, auto-scaling, and CloudWatch alarms.',                       icon:'mdi-cloud-upload',             tags:['AWS','Nginx','SSL'] },
  { title:'Multi-Container Deploy', desc:'Docker Compose orchestration with health checks, volume management, and zero-downtime restarts.',                  icon:'mdi-docker',                   tags:['Docker','Compose'] },
  { title:'K8s Self-Managed',       desc:'On-premise Kubernetes with Ingress, namespaces, resource quotas, and Prometheus monitoring.',                      icon:'mdi-hexagon-multiple-outline', tags:['K8s','Prometheus','Ingress'] },
  { title:'GitOps CI/CD',           desc:'GitHub Actions pipeline with staging gates, automated tests, Slack notifications, and ArgoCD sync.',               icon:'mdi-source-branch',            tags:['GitHub Actions','ArgoCD','GitOps'] },
]
const contacts = [
  { label:'GitHub',   handle:'github.com/yourname',     icon:'mdi-github',   href:'#', color:'linear-gradient(135deg,#1c2128,#444)' },
  { label:'LinkedIn', handle:'linkedin.com/in/yourname', icon:'mdi-linkedin', href:'#', color:'linear-gradient(135deg,#0077b5,#00a0dc)' },
  { label:'Email',    handle:'youremail@gmail.com',      icon:'mdi-email',    href:'#', color:'linear-gradient(135deg,#b91c1c,#ef4444)' },
]

const loading  = ref(true)
const scrolled = ref(false)
const drawer   = ref(false)
const scrollPct= ref(0)
const active   = ref('about')

const starsRef = ref(null)
const cloud1   = ref(null)
const cloud2   = ref(null)
const cloud3   = ref(null)
const sidebarEl= ref(null)

const onScroll = () => {
  scrolled.value = window.scrollY > 60
  const tot = document.documentElement.scrollHeight - window.innerHeight
  scrollPct.value = Math.round((window.scrollY / tot) * 100)
  for (const id of ['contact','projects','experience','skills','about']) {
    const el = document.getElementById(id)
    if (el && window.scrollY >= el.offsetTop - 150) { active.value = id; break }
  }
}
const goto = id => document.getElementById(id)?.scrollIntoView({ behavior:'smooth' })

/* ── Stars ── */
const initStars = () => {
  const cv = starsRef.value; if (!cv) return
  const ctx = cv.getContext('2d')
  const draw = () => {
    cv.width = window.innerWidth; cv.height = window.innerHeight
    ctx.clearRect(0, 0, cv.width, cv.height)
    const n = Math.floor(cv.width * cv.height / 3500)
    for (let i = 0; i < n; i++) {
      const x = Math.random() * cv.width
      const y = Math.random() * cv.height
      const r = Math.random() * 1.1 + 0.1
      const a = Math.random() * 0.65 + 0.25
      ctx.beginPath(); ctx.arc(x, y, r, 0, Math.PI*2)
      ctx.fillStyle = `rgba(190,215,255,${a})`; ctx.fill()
    }
    /* few bright ones */
    for (let i = 0; i < 18; i++) {
      const x = Math.random() * cv.width; const y = Math.random() * cv.height
      ctx.beginPath(); ctx.arc(x, y, 1.4, 0, Math.PI*2)
      ctx.fillStyle = 'rgba(255,255,255,0.9)'; ctx.fill()
      ctx.beginPath(); ctx.arc(x, y, 3, 0, Math.PI*2)
      ctx.fillStyle = 'rgba(150,200,255,0.08)'; ctx.fill()
    }
  }
  draw(); window.addEventListener('resize', draw)
}

/* ── GSAP ── */
const loadGSAP = () => new Promise(res => {
  if (window.gsap && window.ScrollTrigger) { res(); return }
  const s1 = document.createElement('script')
  s1.src = 'https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/gsap.min.js'
  s1.onload = () => {
    const s2 = document.createElement('script')
    s2.src = 'https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/ScrollTrigger.min.js'
    s2.onload = res; document.head.appendChild(s2)
  }; document.head.appendChild(s1)
})

const initAnim = () => {
  const { gsap, ScrollTrigger } = window
  gsap.registerPlugin(ScrollTrigger)

  /* Loader */
  gsap.timeline({ onComplete: () => { loading.value = false; setTimeout(startAnim, 80) } })
    .from('.loader-body',     { scale:.5, opacity:0, duration:.5, ease:'back.out(2)' })
    .to('.loader-icon-wrap',  { y:-14, duration:.5, yoyo:true, repeat:3, ease:'power1.inOut' })
    .from('.ldot',            { scale:0, opacity:0, stagger:.15, duration:.3, ease:'back.out(2)' }, '-=.5')
    .to('.loader-overlay',    { opacity:0, duration:.4, ease:'power2.inOut', delay:.2 })

  /* Clouds */
  const ex = () => window.innerWidth + 360
  gsap.fromTo(cloud1.value, { x:-340 }, { x:ex(), duration:100,  repeat:-1, ease:'none' })
  gsap.fromTo(cloud2.value, { x:-340 }, { x:ex(), duration:145, repeat:-1, ease:'none', delay:-50 })
  gsap.fromTo(cloud3.value, { x:-340 }, { x:ex(), duration:185, repeat:-1, ease:'none', delay:-100 })
}

const startAnim = () => {
  const { gsap, ScrollTrigger } = window

  /* Rings pulse */
  gsap.to('.r1', { scale:1.8, opacity:0, duration:2.2, repeat:-1, ease:'power2.out', transformOrigin:'center' })
  gsap.to('.r2', { scale:1.8, opacity:0, duration:2.2, repeat:-1, ease:'power2.out', delay:1.1, transformOrigin:'center' })

  /* Hero */
  gsap.timeline({ defaults:{ ease:'expo.out' } })
    .from('.hcard',       { y:90, opacity:0, duration:1 })
    .from('.havatar-wrap',{ scale:0, rotation:-90, duration:.85, ease:'back.out(2)' }, '-=.6')
    .from('.eyebrow',     { x:-22, opacity:0, duration:.6 }, '-=.35')
    .from('.hname',       { y:32, opacity:0, duration:.7 }, '-=.4')
    .from('.hrole',       { y:20, opacity:0, duration:.6 }, '-=.4')
    .from('.hdesc',       { y:18, opacity:0, duration:.6 }, '-=.3')
    .from('.hbtns',       { y:18, opacity:0, duration:.55 }, '-=.3')
    .from('.hstat',       { y:18, opacity:0, stagger:.09, duration:.55 }, '-=.3')
    .from('.hline',       { scaleX:0, stagger:.05, duration:.45, transformOrigin:'left' }, '-=1')

  /* Sidebar */
  gsap.from(sidebarEl.value, { x:-55, opacity:0, duration:1, ease:'expo.out', delay:.55 })

  /* Section reveals */
  document.querySelectorAll('.gsec').forEach(el => {
    gsap.from(el, {
      scrollTrigger:{ trigger:el, start:'top 87%', toggleActions:'play none none none' },
      y:55, opacity:0, duration:.9, ease:'expo.out'
    })
  })

  /* Skill tiles */
  gsap.from('.gsk', {
    scrollTrigger:{ trigger:'.sk-grid', start:'top 86%' },
    y:26, opacity:0, scale:.92, stagger:.07, duration:.6, ease:'back.out(1.4)'
  })

  /* Skill bars */
  document.querySelectorAll('.sk-bar').forEach(bar => {
    const pct = bar.dataset.pct + '%'
    ScrollTrigger.create({
      trigger: bar, start:'top 93%',
      onEnter: () => gsap.to(bar, { width:pct, duration:1.4, ease:'expo.out' })
    })
  })

  /* Projects */
  gsap.from('.ptile', {
    scrollTrigger:{ trigger:'#projects', start:'top 86%' },
    y:28, opacity:0, stagger:.1, duration:.7, ease:'expo.out'
  })

  /* Contact */
  gsap.from('.ctile', {
    scrollTrigger:{ trigger:'.cgrid', start:'top 89%' },
    y:20, opacity:0, stagger:.1, duration:.6, ease:'expo.out'
  })

  /* Orb parallax */
  ['.orb-1','.orb-2','.orb-3'].forEach((sel,i) => {
    gsap.to(sel, { y:(i+1)*80, ease:'none', scrollTrigger:{ scrub:2 } })
  })
}

onMounted(async () => {
  window.addEventListener('scroll', onScroll, { passive:true })
  initStars()
  await loadGSAP()
  initAnim()
})
onUnmounted(() => {
  window.removeEventListener('scroll', onScroll)
  window.ScrollTrigger?.getAll().forEach(t => t.kill())
})
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Syne:wght@600;700;800&family=Outfit:wght@300;400;500;600&display=swap');

/* ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   DESIGN TOKENS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ */
:root {
  --bg:        #05090f;
  --surface:   #080d18;
  --card:      rgba(8, 14, 28, 0.88);
  --card2:     rgba(10, 17, 33, 0.92);

  --p:         #5b9cf6;         /* primary blue */
  --p-lo:      rgba(91,156,246, 0.10);
  --p-mid:     rgba(91,156,246, 0.22);
  --p-glow:    rgba(91,156,246, 0.14);
  --p-hi:      rgba(91,156,246, 0.40);
  --cyan:      #34d5f0;

  /* TEXT — force bright */
  --t1: #eef3ff;     /* headings / main */
  --t2: #c2d0ee;     /* body */
  --t3: #8aa0c8;     /* secondary labels */
  --t4: #4e6080;     /* muted */

  /* BORDERS */
  --b:    rgba(91,156,246, 0.13);
  --b-hi: rgba(91,156,246, 0.32);

  /* misc */
  --r1: 22px; --r2: 16px; --r3: 12px;
  --sh: 0 0 0 1px var(--b), 0 0 28px rgba(91,156,246,0.07), 0 6px 48px rgba(0,6,20,0.65);
  --sh-ho: 0 0 0 1px var(--b-hi), 0 0 44px rgba(91,156,246,0.12), 0 8px 56px rgba(0,6,20,0.8);
}

/* ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   GLOBAL FORCE-OVERRIDES (fight Vuetify dark)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ */
.portfolio-app,
.portfolio-app :deep(.v-application__wrap),
.portfolio-app :deep(.v-main),
.portfolio-app :deep(.v-main__wrap) {
  background: var(--bg) !important;
  color: var(--t1) !important;
}

/* Force ALL text inside to be bright by default */
.portfolio-app :deep(*) {
  font-family: 'Outfit', sans-serif !important;
}

/* ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   LOADER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ */
.loader-overlay {
  position:fixed; inset:0; z-index:9999;
  background: radial-gradient(ellipse at center, #0b1530 0%, #030609 100%);
  display:flex; align-items:center; justify-content:center;
}
.loader-body { display:flex; flex-direction:column; align-items:center; gap:16px; }
.loader-icon-wrap {
  width:80px; height:80px; border-radius:50%;
  background: linear-gradient(135deg, #1a3d8a, #2563eb);
  border:1px solid var(--b-hi);
  box-shadow:0 0 30px rgba(91,156,246,0.4), 0 0 60px rgba(91,156,246,0.15);
  display:flex; align-items:center; justify-content:center;
}
.loader-dots { display:flex; gap:8px; }
.ldot {
  width:8px; height:8px; border-radius:50%;
  background:var(--p);
  box-shadow:0 0 10px var(--p), 0 0 20px rgba(91,156,246,0.4);
}
.loader-label {
  font-family:'Syne', sans-serif !important;
  color:var(--t3); font-size:.8rem; letter-spacing:3px; text-transform:uppercase; margin:0;
}
.loader-fade-leave-active { transition:opacity .45s; }
.loader-fade-leave-to     { opacity:0; }

/* ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   SCROLL BAR
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ */
.scroll-progress {
  position:fixed; top:0; left:0; height:2px; z-index:9999;
  background:linear-gradient(90deg, var(--p), var(--cyan));
  box-shadow:0 0 10px var(--p), 0 0 20px rgba(91,156,246,0.3);
  transition:width .1s linear; border-radius:0 2px 2px 0;
}

/* ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   NIGHT BACKGROUND
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ */
.night-bg {
  position:fixed; inset:0; z-index:0; overflow:hidden; pointer-events:none;
  background:
    radial-gradient(ellipse 90% 55% at 55% -5%,  rgba(12,30,70,0.95) 0%, transparent 65%),
    radial-gradient(ellipse 70% 45% at 10% 100%, rgba(8,20,55,0.8)   0%, transparent 60%),
    radial-gradient(ellipse 50% 35% at 95% 60%,  rgba(5,15,45,0.6)   0%, transparent 55%),
    var(--bg);
}
.stars-layer { position:absolute; inset:0; width:100%; height:100%; }

.orb-1, .orb-2, .orb-3 { position:absolute; border-radius:50%; filter:blur(90px); }
.orb-1 { width:700px; height:550px; top:-180px; right:-120px; background:radial-gradient(rgba(30,70,180,0.18),transparent 70%); }
.orb-2 { width:550px; height:450px; bottom:-60px; left:-140px; background:radial-gradient(rgba(20,55,160,0.15),transparent 70%); }
.orb-3 { width:450px; height:450px; top:38%; left:36%;          background:radial-gradient(rgba(40,180,240,0.06),transparent 70%); }

.ncloud { position:absolute; }
.nc1 { width:280px; top:4%; }
.nc2 { width:360px; top:30%; }
.nc3 { width:220px; top:66%; }

/* ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   NAVBAR
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ */
.nb {
  background: rgba(5,9,18,0.72) !important;
  backdrop-filter: blur(22px) !important;
  border-bottom: 1px solid var(--b) !important;
  box-shadow: 0 1px 0 var(--b-hi), 0 4px 30px rgba(0,0,0,0.5) !important;
  z-index:100 !important; transition:background .3s !important;
}
.nb-scrolled { background:rgba(3,6,14,0.92) !important; }

.brand { display:flex; align-items:center; gap:10px; }
.brand-ico {
  width:30px; height:30px; border-radius:8px;
  background:var(--p-lo); border:1px solid var(--p-mid);
  box-shadow:0 0 14px var(--p-glow);
  display:flex; align-items:center; justify-content:center;
}
.brand-name {
  font-family:'Syne', sans-serif !important;
  font-weight:700; font-size:1.05rem; color:var(--t1) !important; letter-spacing:-.2px;
}

.npill {
  background:transparent; border:none; padding:6px 15px; border-radius:20px;
  font-size:.86rem; font-weight:500; color:var(--t3) !important;
  cursor:pointer; transition:all .2s;
}
.npill:hover { background:var(--p-lo); color:var(--t1) !important; }
.npill-active {
  background:var(--p-lo); color:var(--p) !important;
  border:1px solid var(--p-mid);
  box-shadow:0 0 0 1px var(--p-mid), inset 0 0 14px var(--p-glow);
}

.mob-drawer { background:rgba(6,11,22,0.97) !important; border-left:1px solid var(--b) !important; }
.mob-item { color:var(--t2) !important; }
.mob-item :deep(.v-list-item-title) { color:var(--t2) !important; }

/* ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   MAIN
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ */
.pmain { position:relative; z-index:1; }

/* ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   GLASS CARD SYSTEM
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ */
.gc {
  background:var(--card) !important;
  border:1px solid var(--b); border-radius:var(--r1);
  backdrop-filter:blur(22px);
  box-shadow:var(--sh);
  transition:border-color .3s, box-shadow .3s;
}
.gc:hover { border-color:var(--b-hi); box-shadow:var(--sh-ho); }

.gc-sm {
  background:var(--card2) !important;
  border:1px solid var(--b); border-radius:var(--r2);
  backdrop-filter:blur(18px);
  box-shadow:0 0 0 1px var(--b), 0 0 20px rgba(91,156,246,0.05), 0 4px 24px rgba(0,6,20,0.6);
}
.gc-sm:hover { border-color:var(--b-hi); }

/* ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   HERO
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ */
.hcard { padding:54px 48px 0; position:relative; overflow:hidden; }
@media(max-width:600px){ .hcard { padding:34px 18px 0; } }

.hcorner {
  position:absolute; top:0; right:0; width:240px; height:240px; pointer-events:none;
  background:radial-gradient(circle at top right, rgba(91,156,246,0.07), transparent 70%);
}
.hgrid {
  position:absolute; inset:0; pointer-events:none;
  display:flex; flex-direction:column; justify-content:space-evenly;
}
.hline {
  display:block; height:1px;
  background:linear-gradient(90deg, transparent 0%, rgba(91,156,246,0.18) 35%, rgba(91,156,246,0.18) 65%, transparent 100%);
}

.hinner { display:flex; align-items:flex-start; gap:32px; flex-wrap:wrap; position:relative; z-index:1; }

/* avatar */
.havatar-wrap { position:relative; flex-shrink:0; }
.havatar {
  width:88px; height:88px; border-radius:50%; position:relative; z-index:2;
  background:linear-gradient(135deg,#162e70,#2563eb);
  border:1px solid rgba(91,156,246,0.45);
  box-shadow:0 0 0 1px rgba(91,156,246,0.18), 0 0 28px rgba(91,156,246,0.30), 0 0 60px rgba(91,156,246,0.12);
  display:flex; align-items:center; justify-content:center;
}
.hring {
  position:absolute; border-radius:50%;
  border:1px solid rgba(91,156,246,0.35);
  width:88px; height:88px; top:50%; left:50%; transform:translate(-50%,-50%);
}

/* eyebrow */
.eyebrow {
  display:inline-flex; align-items:center; gap:7px;
  font-size:.74rem; font-weight:700; letter-spacing:1.5px; text-transform:uppercase;
  color:#4ade80 !important; margin-bottom:12px;
}
.edot {
  width:7px; height:7px; border-radius:50%; background:#4ade80; flex-shrink:0;
  box-shadow:0 0 8px #4ade80, 0 0 18px rgba(74,222,128,.35);
  animation:gpulse 2s infinite;
}
@keyframes gpulse {
  0%,100% { box-shadow:0 0 8px #4ade80, 0 0 18px rgba(74,222,128,.35); }
  50%      { box-shadow:0 0 14px #4ade80, 0 0 32px rgba(74,222,128,.45); }
}

.hname {
  font-family:'Syne', sans-serif !important;
  font-size:clamp(2rem,5.5vw,3.3rem); font-weight:800;
  line-height:1.04; letter-spacing:-2px;
  color:var(--t1) !important;
  text-shadow:0 0 60px rgba(91,156,246,0.2);
  margin-bottom:14px;
}
.hrole { margin-bottom:16px; }
.rbadge {
  display:inline-flex; align-items:center; padding:5px 14px; border-radius:20px;
  background:var(--p-lo); color:var(--p) !important; font-size:.82rem; font-weight:600;
  border:1px solid var(--p-mid); box-shadow:0 0 14px var(--p-glow);
}
.htxt { flex:1; min-width:220px; }
.hdesc {
  color:var(--t2) !important; font-size:.95rem; line-height:1.82;
  margin-bottom:28px; max-width:430px;
}

.hbtns { display:flex; gap:12px; flex-wrap:wrap; }
.btn-prim {
  display:inline-flex; align-items:center; padding:11px 24px; border-radius:12px;
  background:linear-gradient(135deg,#1a40b0,#2563eb);
  border:1px solid rgba(91,156,246,0.50);
  box-shadow:0 0 0 1px rgba(91,156,246,0.18), 0 0 22px rgba(91,156,246,0.22), 0 4px 18px rgba(0,5,20,0.5);
  color:#fff !important; font-size:.88rem; font-weight:600; cursor:pointer; transition:all .25s;
}
.btn-prim:hover {
  transform:translateY(-2px);
  box-shadow:0 0 0 1px rgba(91,156,246,0.4), 0 0 36px rgba(91,156,246,0.32), 0 8px 28px rgba(0,5,20,0.6);
}
.btn-ghost {
  display:inline-flex; align-items:center; padding:11px 24px; border-radius:12px;
  background:rgba(91,156,246,0.06); border:1px solid var(--b-hi);
  color:var(--t2) !important; font-size:.88rem; font-weight:600; cursor:pointer; transition:all .25s;
}
.btn-ghost:hover { background:var(--p-lo); color:var(--t1) !important; transform:translateY(-2px); }

/* stats */
.hstats {
  display:flex; border-top:1px solid var(--b);
  margin-top:40px; position:relative; z-index:1;
}
.hstat { flex:1; padding:20px 12px; text-align:center; border-right:1px solid var(--b); }
.hstat:last-child { border-right:none; }
.hstat-val {
  font-family:'Syne', sans-serif !important; font-size:1.55rem; font-weight:800;
  color:var(--p) !important; letter-spacing:-.5px;
  text-shadow:0 0 22px rgba(91,156,246,0.5);
}
.hstat-lbl { font-size:.71rem; color:var(--t3) !important; margin-top:4px; letter-spacing:.3px; }

/* ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   SIDEBAR
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ */
.side-sticky { position:sticky; top:90px; }
.scard { padding:20px; }

.savatar {
  width:68px; height:68px; border-radius:50%; align-self:center; flex-shrink:0;
  background:linear-gradient(135deg,#162e70,#2563eb);
  border:1px solid rgba(91,156,246,0.32);
  box-shadow:0 0 22px rgba(91,156,246,0.22);
  display:flex; align-items:center; justify-content:center; margin:0 auto 10px;
}
.sname  { font-family:'Syne',sans-serif !important; font-weight:700; font-size:.94rem; color:var(--t1) !important; }
.srole  { font-size:.77rem; color:var(--t3) !important; margin-top:2px; }
.sloc   { font-size:.73rem; color:var(--t4) !important; display:flex; align-items:center; justify-content:center; margin-top:5px; }

.snav-lbl { font-size:.67rem; font-weight:700; letter-spacing:2px; text-transform:uppercase; color:var(--t4) !important; margin-bottom:8px; }
.snav-item {
  display:flex; align-items:center; padding:9px 12px; border-radius:10px; width:100%;
  background:transparent; border:none; cursor:pointer; text-align:left;
  font-size:.86rem; font-weight:500; color:var(--t3) !important; transition:all .2s;
}
.snav-item:hover { background:var(--p-lo); color:var(--t1) !important; transform:translateX(3px); }
.snav-active {
  background:var(--p-lo) !important; color:var(--p) !important;
  border:1px solid var(--b-hi);
  box-shadow:inset 0 0 14px var(--p-glow);
}
.sarrow { opacity:0; transition:opacity .2s; }
.snav-item:hover .sarrow, .snav-active .sarrow { opacity:1; }

.avail-card { display:flex; align-items:center; gap:12px; }
.apulse {
  width:9px; height:9px; border-radius:50%; background:#4ade80; flex-shrink:0;
  box-shadow:0 0 8px #4ade80, 0 0 18px rgba(74,222,128,.35); animation:gpulse 2s infinite;
}
.atitle { font-size:.84rem; font-weight:600; color:var(--t1) !important; }
.asub   { font-size:.73rem; color:var(--t3) !important; }

/* ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   CONTENT SECTIONS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ */
.csec { margin-bottom:20px; }
.ccard { padding:36px; position:relative; overflow:hidden; }
@media(max-width:600px){ .ccard { padding:20px 16px; } }

.chip {
  display:inline-flex; align-items:center; padding:4px 12px; border-radius:20px;
  background:var(--p-lo); color:var(--p) !important; font-size:.72rem; font-weight:700;
  letter-spacing:.8px; text-transform:uppercase; border:1px solid var(--p-mid);
  box-shadow:0 0 12px var(--p-glow);
}
.ctitle {
  font-family:'Syne',sans-serif !important; font-size:1.5rem; font-weight:800;
  color:var(--t1) !important; letter-spacing:-.5px; margin-bottom:18px;
}
.cbody { color:var(--t2) !important; font-size:.95rem; line-height:1.82; }

.tags { display:flex; flex-wrap:wrap; gap:8px; }
.tag {
  padding:4px 13px; border-radius:20px;
  background:rgba(91,156,246,0.07); border:1px solid var(--b);
  font-size:.75rem; font-weight:500; color:var(--t2) !important;
}

/* ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   SKILLS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ */
.sk-grid { display:grid; grid-template-columns:repeat(auto-fill,minmax(190px,1fr)); gap:12px; }
.sk-tile {
  background:rgba(7,12,24,0.75) !important; border:1px solid var(--b); border-radius:var(--r3);
  padding:15px; display:flex; flex-direction:column; gap:11px;
  transition:border-color .25s, box-shadow .25s, transform .25s;
}
.sk-tile:hover {
  border-color:var(--b-hi); transform:translateY(-4px);
  box-shadow:0 0 24px rgba(91,156,246,0.1);
}
.sk-top { display:flex; align-items:center; gap:11px; }
.sk-ico {
  width:36px; height:36px; border-radius:10px; flex-shrink:0;
  background:linear-gradient(135deg,#162e70,#2563eb);
  border:1px solid rgba(91,156,246,0.28);
  box-shadow:0 0 14px rgba(91,156,246,0.18);
  display:flex; align-items:center; justify-content:center;
}
.sk-name { font-weight:600; font-size:.88rem; color:var(--t1) !important; }
.sk-lv   { font-size:.71rem; color:var(--t4) !important; margin-top:1px; }
.sk-track { height:3px; background:rgba(91,156,246,0.10); border-radius:4px; overflow:hidden; }
.sk-bar {
  height:100%; width:0;
  background:linear-gradient(90deg, #2563eb, var(--cyan));
  border-radius:4px;
  box-shadow:0 0 8px rgba(52,213,240,0.45);
}

/* ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   TIMELINE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ */
.tl { position:relative; padding-left:26px; }
.tl::before {
  content:''; position:absolute; left:8px; top:6px; bottom:6px; width:1.5px;
  background:linear-gradient(to bottom,var(--p),transparent);
  box-shadow:0 0 6px rgba(91,156,246,0.35);
}
.tl-item  { position:relative; padding-bottom:22px; }
.tl-last  { padding-bottom:0; }
.tl-dot {
  position:absolute; left:-28px; top:5px; width:26px; height:26px; border-radius:50%; z-index:1;
  background:linear-gradient(135deg,#162e70,#2563eb);
  border:1px solid rgba(91,156,246,0.42);
  box-shadow:0 0 14px rgba(91,156,246,0.32);
  display:flex; align-items:center; justify-content:center;
}
.tl-body {
  background:rgba(7,12,24,0.65); border:1px solid var(--b); border-radius:var(--r3);
  padding:15px 17px; transition:border-color .2s, transform .2s;
}
.tl-body:hover { border-color:var(--b-hi); transform:translateX(4px); }
.tl-head { display:flex; justify-content:space-between; align-items:flex-start; gap:10px; margin-bottom:8px; }
.tl-role { font-weight:700; font-size:.92rem; color:var(--t1) !important; }
.tl-co   { font-size:.77rem; color:var(--p)  !important; font-weight:500; margin-top:2px; }
.tl-yr   { font-size:.73rem; color:var(--t4) !important; white-space:nowrap; flex-shrink:0; }
.tl-desc { font-size:.86rem; color:var(--t2) !important; line-height:1.75; margin-bottom:10px; }
.tl-tags { display:flex; flex-wrap:wrap; gap:6px; }
.tl-tag {
  padding:3px 10px; border-radius:20px; font-size:.70rem; font-weight:600;
  background:var(--p-lo); color:var(--p) !important; border:1px solid var(--p-mid);
}

/* ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   PROJECTS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ */
.ptile {
  background:rgba(7,12,24,0.65); border:1px solid var(--b); border-radius:var(--r3);
  padding:20px; height:100%; cursor:pointer; transition:all .25s;
}
.ptile:hover { border-color:var(--b-hi); transform:translateY(-4px); box-shadow:0 0 26px rgba(91,156,246,0.1); }
.phead { display:flex; justify-content:space-between; align-items:flex-start; margin-bottom:13px; }
.pico {
  width:40px; height:40px; border-radius:11px;
  background:linear-gradient(135deg,#162e70,#2563eb);
  border:1px solid rgba(91,156,246,0.3);
  box-shadow:0 0 16px rgba(91,156,246,0.2);
  display:flex; align-items:center; justify-content:center;
}
.parr { color:var(--t4) !important; transition:transform .2s, color .2s; }
.ptile:hover .parr { transform:translate(3px,-3px); color:var(--p) !important; }
.ptitle { font-weight:700; font-size:.92rem; color:var(--t1) !important; margin-bottom:6px; }
.pdesc  { font-size:.84rem; color:var(--t2) !important; line-height:1.72; margin-bottom:13px; }
.ptags  { display:flex; flex-wrap:wrap; gap:6px; }
.ptag {
  padding:3px 10px; border-radius:20px; font-size:.70rem; font-weight:600;
  background:rgba(91,156,246,0.06); border:1px solid var(--b); color:var(--t3) !important;
}

/* ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   CONTACT
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ */
.contact-wrap { overflow:hidden; }
.cglow {
  position:absolute; width:380px; height:380px; border-radius:50%;
  background:radial-gradient(circle,rgba(91,156,246,0.07),transparent 70%);
  top:-110px; right:-80px; pointer-events:none;
}
.cgrid { display:flex; flex-direction:column; gap:10px; position:relative; z-index:1; }
.ctile {
  display:flex; align-items:center; gap:15px; padding:15px 17px;
  background:rgba(7,12,24,0.65); border:1px solid var(--b); border-radius:var(--r3);
  text-decoration:none; transition:all .22s;
}
.ctile:hover { transform:translateX(6px); border-color:var(--b-hi); box-shadow:0 0 20px rgba(91,156,246,0.08); }
.cico {
  width:42px; height:42px; border-radius:11px; flex-shrink:0;
  display:flex; align-items:center; justify-content:center;
  box-shadow:0 4px 14px rgba(0,0,0,0.5);
}
.cplat   { font-size:.70rem; font-weight:700; letter-spacing:1px; text-transform:uppercase; color:var(--t4) !important; margin-bottom:3px; }
.chandle { font-size:.88rem; font-weight:600; color:var(--t1) !important; }
.carr { color:var(--t4) !important; transition:transform .2s, color .2s; }
.ctile:hover .carr { transform:translate(3px,-3px); color:var(--p) !important; }
</style>