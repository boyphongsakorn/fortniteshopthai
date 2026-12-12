<script>
    import { page } from '$app/stores';
    import Carousel from 'svelte-carousel';
    import Swal from 'sweetalert2'

    const out = $page.url.searchParams.get('out');
    const order = $page.url.searchParams.get('order');
    let itemNoLayout
    let showBaht = false;
    let showInfo = false;

    // V-Bucks to Thai Baht conversion rates
    // 800 V-Bucks = 199 Baht, 2400 = 500, 4500 = 799, 12500 = 1999
    // Calculate rate: approximately 0.24875 baht per V-Buck for small amounts
    // But we use tiered pricing based on best value
    function vbucksToBaht(vbucks) {
        if (vbucks <= 0) return 0;

        let rate;
        //if (vbucks >= 12500) {
        if (vbucks >= 4500+((12500-4500)/2)) {
            rate = 1999 / 12500;
        //} else if (vbucks >= 4500) {
        } else if (vbucks >= 2400+((4500-2400)/2) && vbucks < 4500) {
            rate = 799 / 4500;
        } else if (vbucks >= 2400) {
            rate = 500 / 2400;
        } else {
            rate = 199 / 800;
        }

        return Math.ceil(vbucks * rate);
    }

    function formatPrice(vbucks) {
        if (showBaht) {
            return vbucksToBaht(vbucks);
        }
        return vbucks;
    }

    function priceTooltip(vbucks) {
        if (showBaht || !vbucks) return '';
        return `ประมาณ ${vbucksToBaht(vbucks)} บาท`;
    }

    // Currency icon URLs
    const vbuckIcon = 'https://fortnite-api.com/images/vbuck.png';
    const bahtIcon = 'https://raw.githubusercontent.com/boyphongsakorn/fortniteshopthai/refs/heads/main/static/baht.png';
    const defaultShopURL = 'https://www.fortnite.com/item-shop?creator-code=boyalone99';

    $: currencyIcon = showBaht ? bahtIcon : vbuckIcon;

    function withCreatorCode(url) {
        if (!url) return defaultShopURL;
        const absolute = url.startsWith('http') ? url : 'https://www.fortnite.com' + url;
        return absolute + (absolute.includes('?') ? '&' : '?') + 'creator-code=boyalone99';
    }

    function normalizeName(value = '') {
        return value.normalize('NFKD').replace(/[\u0300-\u036f]/g, '').toLowerCase().replace(/[^a-z0-9]+/g, '');
    }

    // fortnite-api.com does not expose web URLs, so resolve each entry to its own
    // fortnite.com page using itemshop.gg's free shop feed, which lists the
    // item-specific sourceUrl for every offer.
    async function getItemLinkResolver() {
        try {
            const res = await fetch('https://itemshop.gg/api/v1/shop/fortnite', { signal: AbortSignal.timeout(12000) });
            if (!res.ok) throw new Error(`itemshop.gg responded with ${res.status}`);
            const shop = (await res.json()).data;
            const items = shop.sections.flatMap(section => section.items);
            const byId = new Map(items.filter(item => item.id).map(item => [item.id, item]));
            const bundles = items.filter(item => item.type === 'Bundle');
            const bundleContents = new Map(bundles.map(bundle => [
                bundle.id,
                new Set((bundle.contents || []).map(content => content.itemKey.split(':').pop()))
            ]));

            return (entry) => {
                const ids = ['brItems', 'tracks', 'instruments', 'cars', 'legoKits']
                    .flatMap(key => (entry[key] || []).map(item => item.id));
                let match;

                // Bundles need their contents matched, since their id is not the id of a cosmetic.
                if (entry.bundle) {
                    const wantedName = normalizeName(entry.bundle.name).replace(/bundle$/, '');

                    // Prefer the bundle offer with the same name.
                    match = bundles.find(bundle => normalizeName(bundle.name).replace(/bundle$/, '') === wantedName);

                    // Some offers are grouped under a cosmetic's name (outfit + back bling, etc.).
                    if (!match) {
                        match = items.find(item => {
                            if (normalizeName(item.name).replace(/bundle$/, '') !== wantedName) return false;
                            const contents = new Set((item.contents || []).map(content => content.itemKey.split(':').pop()));
                            return ids.length > 0 && ids.filter(id => contents.has(id)).length / ids.length >= 0.5;
                        });
                    }

                    if (!match && ids.length) {
                        let bestScore = 0;
                        for (const bundle of bundles) {
                            const contents = bundleContents.get(bundle.id) || new Set();
                            const coverage = ids.filter(id => contents.has(id)).length / ids.length;
                            const bundleName = normalizeName(bundle.name).replace(/bundle$/, '');
                            const nameBonus = wantedName && bundleName && (bundleName.includes(wantedName) || wantedName.includes(bundleName)) ? 0.25 : 0;
                            const score = coverage + nameBonus;
                            if (score > bestScore) {
                                bestScore = score;
                                match = bundle;
                            }
                        }
                        if (bestScore < 0.5) match = undefined;
                    }
                }

                if (!match) {
                    for (const id of ids) {
                        if (byId.has(id)) {
                            match = byId.get(id);
                            break;
                        }
                    }
                }

                if (!match) {
                    const names = [entry.bundle?.name, ...['brItems', 'tracks', 'instruments', 'cars', 'legoKits']
                        .flatMap(key => (entry[key] || []).map(item => item.name))].filter(Boolean);
                    for (const name of names) {
                        const wanted = normalizeName(name);
                        match = items.find(item => normalizeName(item.name) === wanted);
                        if (match) break;
                    }
                }

                return match?.sourceUrl ? withCreatorCode(match.sourceUrl) : defaultShopURL;
            };
        } catch (error) {
            console.log(error);
            return () => defaultShopURL;
        }
    }

    // Showcase videos come from a separate feed; links no longer depend on it.
    async function getShowcaseVideos() {
        try {
            const res = await fetch('https://localpost.teamquadb.in.th/fortniteitemshop', { signal: AbortSignal.timeout(6000) });
            if (!res.ok) throw new Error(`showcase feed responded with ${res.status}`);
            const data = await res.json();
            return new Map((data.shop || [])
                .filter(item => item.offerId)
                .map(item => [item.offerId, (item.video || '').split('?')[0]]));
        } catch (error) {
            console.log(error);
            return new Map();
        }
    }

    async function getallfortniteskins() {
        // old
        const res = await fetch('https://fortnite-api.com/v2/shop');
        let data = await res.json();
        //console.log(data);
        //order same rank by regularPrice
        data.data.entries.sort((a, b) => (b.regularPrice > a.regularPrice) ? 1 : -1);
        //order same rank by sortPriority
        data.data.entries.sort((a, b) => (b.sortPriority > a.sortPriority) ? 1 : -1);
        //order same rank by regularPrice
        // data.data.entries.sort((a, b) => (a.regularPrice > b.regularPrice) ? 1 : -1);
        //order by banner.intensity == 'High' is first
        // data.data.entries.sort((a, b) => (b.banner?.intensity == 'High' && a.banner?.intensity == 'High') ? 1 : -1);
        //order by have bundle is first
        // data.data.entries.sort((a, b) => (b.bundle && a.bundle) ? 1 : -1);
        //order by layoutId
        data.data.entries.sort((a, b) => (a.layoutId > b.layoutId) ? 1 : -1);
        //get item don't have layout to new array
        //itemNoLayout = data.data.entries.filter(item => !item.layout);
        //remove data.data.entries don't have layout
        //data.data.entries = data.data.entries.filter(item => item.layout);
        //reorder data.data.entries by layout.rank
        data.data.entries.sort((a, b) => b.layout && a.layout ? (b.layout.rank > a.layout.rank) ? 1 : -1 : -1);
        //remove all layout.name == 'Jam Tracks' and 'OG Season Shop'
        data.data.entries = data.data.entries.filter(item => item.layout ? item.layout.name != 'Jam Tracks' && item.layout.name != 'OG Season Shop' && item.layout.name != 'Prove Your Power' : item.layoutId == 'alc.0' ? false : true);
        console.log(data.data.entries);
        const [resolveItemLink, showcaseVideos] = await Promise.all([
            getItemLinkResolver(),
            getShowcaseVideos()
        ]);
        for (let i = 0; i < data.data.entries.length; i++) {
            data.data.entries[i].webURL = resolveItemLink(data.data.entries[i]);
            data.data.entries[i].video = showcaseVideos.get(data.data.entries[i].offerId) || '';
            //check data.data.entries[i].outDate is less than 24 hours add data.data.entries[i].outDateToday is true
            if (new Date(data.data.entries[i].outDate).getTime() - new Date().getTime() < 24 * 60 * 60 * 1000) {
                data.data.entries[i].outDateToday = true;
            } else {
                data.data.entries[i].outDateToday = false;
            }
        }
        if (out) {
            //get only item that outDate is today by outDate == today
            data.data.entries = data.data.entries.filter(item => item.outDate.slice(0, 10) == new Date().toISOString().slice(0, 10));
        }
        if (order) {
            //order by outDate ascending
            data.data.entries.sort((a, b) => (a.outDate > b.outDate) ? 1 : -1);
        }
        Swal.close();
        return data.data.entries;
    }

    function thaiDate(date) {
        const options = { year: 'numeric', month: 'long', day: 'numeric' };
        return new Date(date).toLocaleDateString('th-TH', options) + ' เวลา ' + new Date(date).toLocaleTimeString('th-TH').slice(0, 5) + ' น.';
    }

    function thaiDateShort(date) {
        //day/month/year format
        return new Date(date).toLocaleDateString('th-TH').slice(0, 10);
    }

    function thaiDateAndShortYear(date) {
        //day/month/year format
        //return new Date(date).toLocaleDateString('th-TH').slice(0, 3) + '/' + (new Date(date).getFullYear() + 543).toString().slice(2, 4);
        return new Date(date).getDate() + '/' + (new Date(date).getMonth() + 1) + '/' + (new Date(date).getFullYear() + 543).toString().slice(2, 4);
    }

    function shopout() {
        //if less 7 hours to 00:00 (UTC time) return วันนี้
        if (new Date().getUTCHours() >= 17) {
            return 'วันนี้ (7 โมงเช้า)';
        } else {
            return 'พรุ่งนี้ (7 โมงเช้า)';
        }
    }

    function load() {
        window.location.href = '';
    }

    let innerWidth = 0
    let timerInterval;

    function loading() {
        try {
            Swal.fire({
                title: "กำลังโหลดข้อมูล...",
                // html: "I will close in <b></b> milliseconds.",
                // timer: 2000,
                timerProgressBar: true,
                didOpen: () => {
                    Swal.showLoading();
                    // const timer = Swal.getPopup().querySelector("b");
                    timerInterval = setInterval(() => {
                        timer.textContent = `${Swal.getTimerLeft()}`;
                    }, 100);
                },
                willClose: () => {
                    clearInterval(timerInterval);
                    Swal.hideLoading();
                }
            }).then((result) => {
                /* Read more about handling dismissals below */
                if (result.dismiss === Swal.DismissReason.timer) {
                    console.log("I was closed by the timer");
                    Swal.hideLoading();
                }
            });
        } catch (error) {
            console.log(error);
        }
    }
</script>
<style>
.price-tooltip {
  position: relative;
  display: block;
  margin-top: 0.3rem;
}
.price-tooltip[data-tooltip]:hover::after {
  content: attr(data-tooltip);
  position: absolute;
  left: 0;
  bottom: calc(100% + 0.4rem);
  white-space: nowrap;
  background: rgba(0, 0, 0, 0.85);
  color: white;
  font-size: 0.75rem;
  padding: 0.2rem 0.4rem;
  border-radius: 0.35rem;
  transform: translateY(-0.25rem);
  z-index: 50;
  pointer-events: none;
}
.price-tooltip[data-tooltip='']::after {
  content: none;
}
</style>
<svelte:window bind:innerWidth/>



<!--h1>Welcome to SvelteKit</h1>
<p>Visit <a href="https://svelte.dev/docs/kit">svelte.dev/docs/kit</a> to read the documentation</p-->

{#await getallfortniteskins()}
	<!-- <p>กำลังโหลดข้อมูล...</p> -->
    {loading()}
{:then posts}
<div class="container max-w-screen-xl mx-auto p-4 text-white">
    <div class="grid grid-cols-2">
        <div>
            {#if out}
            <a class="bg-blue-500 hover:bg-blue-700 text-sm text-white font-bold p-2 mb-2 rounded inline-flex truncate" href="/" on:click="{() => window.location.href = '/'}">
                ของที่จะออก{shopout()}
                <svg fill="none" viewBox="0 0 24 24" height="20" width="20" xmlns="http://www.w3.org/2000/svg">
                    <path xmlns="http://www.w3.org/2000/svg" d="M5.29289 5.29289C5.68342 4.90237 6.31658 4.90237 6.70711 5.29289L12 10.5858L17.2929 5.29289C17.6834 4.90237 18.3166 4.90237 18.7071 5.29289C19.0976 5.68342 19.0976 6.31658 18.7071 6.70711L13.4142 12L18.7071 17.2929C19.0976 17.6834 19.0976 18.3166 18.7071 18.7071C18.3166 19.0976 17.6834 19.0976 17.2929 18.7071L12 13.4142L6.70711 18.7071C6.31658 19.0976 5.68342 19.0976 5.29289 18.7071C4.90237 18.3166 4.90237 17.6834 5.29289 17.2929L10.5858 12L5.29289 6.70711C4.90237 6.31658 4.90237 5.68342 5.29289 5.29289Z" fill="#0D0D0D"></path>
                </svg>
            </a>
            {:else}
            <a class="bg-blue-500 hover:bg-blue-700 text-sm text-white font-bold p-2 mb-2 rounded inline-flex truncate" href="/?out=true" on:click="{() => window.location.href = '/?out=true'}">
                ของที่จะออก{shopout()}
            </a>
            {/if}
            <a class="bg-blue-500 hover:bg-blue-700 text-sm text-white font-bold p-2 mb-2 rounded inline-flex truncate" href="/?out=true" on:click="{() => window.location.href = '/?order=true'}">
                เรียงตามวันที่จะออก
            </a>
            <!-- <button class="bg-green-500 hover:bg-green-700 text-sm text-white font-bold p-2 mb-2 rounded inline-flex truncate" on:click="{() => showBaht = !showBaht}">
                {showBaht ? '฿ บาท → V-Bucks' : 'V-Bucks → ฿ บาท'}
            </button> -->
            <button class="bg-green-500 hover:bg-green-700 text-sm text-white font-bold p-2 mb-2 rounded inline-flex truncate" on:click="{() => showBaht = !showBaht}">
                {showBaht ? '฿ บาท → V-Bucks' : 'V-Bucks → ฿ บาท'}
            </button>
            <button class="bg-gray-700 hover:bg-gray-600 text-sm text-white font-bold p-2 mb-2 rounded inline-flex truncate" on:click="{() => showInfo = true}" aria-label="ข้อมูลการแปลงราคา">
                ⓘ
            </button>
        </div>
        <div class="text-end">
            <a class="bg-slate-50 hover:bg-slate-100 text-sm text-black font-bold p-2 mb-2 rounded inline-flex max-sm:hidden" href="https://fortnite.com/@boyalone99" target="_blank">
                Favorite boyalone99 ใน Fortnite
            </a>
            <a class="bg-purple-700 hover:bg-purple-600 text-sm font-bold p-2 mb-2 rounded inline-flex max-sm:hidden" href="https://twitch.tv/boyalone99" target="_blank">
                ติดตาม boyalone99 บน Twitch
            </a>
            <a class="bg-slate-50 hover:bg-slate-100 text-sm text-black font-bold p-2 mb-2 rounded inline-flex sm:hidden" href="https://fortnite.com/@boyalone99" target="_blank">
                Fortnite
            </a>
            <a class="bg-purple-700 hover:bg-purple-600 text-sm font-bold p-2 mb-2 rounded inline-flex sm:hidden" href="https://twitch.tv/boyalone99" target="_blank">
                Twitch
            </a>
        </div>
    </div>
    <div class="grid grid-cols-4 gap-4">
        {#each posts as post, i}
            {#if i === 0 || (posts[i - 1].layoutId !== post.layoutId && posts[i - 1].layout?.name !== post.layout?.name)}
                {#if post.layout?.name}
                    <h2 class="col-span-4 text-2xl font-bold mt-4 mb-2">{post.layout.name}</h2>
                {/if}
            {/if}
            {#if post.bundle}
                {#if post.tileSize == 'Size_1_x_1'}
                    {#if post.colors.color2}
                        <a class="relative col-span-2 md:col-span-1 max-md:aspect-[1/1] aspect-[.627] rounded-lg" href={post.webURL} style="background-image: url(https://img.gs/fhcphvsghs/quality=low/{post.bundle.image}), linear-gradient(180deg, #{post.colors.color1} 0%, #{post.colors.color2} 50%, #{post.colors.color3} 100%); background-size: cover; background-position: 50% 10%;">
                            <div class="grid justify-items-stretch inline-grid grid-cols-10 w-full">
                                {#if post.banner?.backendValue == 'New'}
                                <span class="justify-self-start rounded-lg bg-yellow-300 m-2 px-2 py-1 text-lg font-bold text-black">มาใหม่!</span>
                                {:else if post.regularPrice-post.finalPrice > 0}
                                <span class="justify-self-start col-span-3 rounded-lg bg-white m-2 px-2 py-1 text-lg max-lg:text-sm truncate font-bold text-black">ลด {formatPrice(post.regularPrice-post.finalPrice)}</span>
                                <span class="justify-self-end col-span-7 rounded-lg bg-white m-2 px-2 py-1 text-lg max-lg:text-sm truncate font-bold text-black">ออก {thaiDateAndShortYear(post.outDate)}</span>
                                {:else}
                                <span class="justify-self-end col-span-10 rounded-lg bg-white m-2 px-2 py-1 text-lg max-md:text-sm font-bold text-black">ออก {thaiDateShort(post.outDate)}</span>
                                {/if}
                            </div>
                            <div class="absolute inset-x-0 bottom-0 py-1 md:py-4 rounded-b-lg backdrop-blur-md">
                                <span class="ml-4">
                                    {post.bundle.name}
                                </span>
                                {#if post.regularPrice-post.finalPrice > 0}
                                <p class="text-sm md:text-lg text-bold price-tooltip" title={priceTooltip(post.finalPrice)} data-tooltip={priceTooltip(post.finalPrice)}><img class="ml-4 w-[25px] inline" src={currencyIcon} />{formatPrice(post.finalPrice)} <spin class="inline line-through">{formatPrice(post.regularPrice)}</spin></p>
                                {:else}
                                <p class="text-sm md:text-lg text-bold price-tooltip" title={priceTooltip(post.finalPrice)} data-tooltip={priceTooltip(post.finalPrice)}><img class="ml-4 w-[25px] inline" src={currencyIcon} />{formatPrice(post.finalPrice)}</p>
                                {/if}
                            </div>
                        </a>
                    {:else}
                        <a class="relative col-span-2 md:col-span-1 max-md:aspect-[1/1] aspect-[.627] rounded-lg" href={post.webURL} style="background-image: url(https://img.gs/fhcphvsghs/quality=low/{post.bundle.image}), linear-gradient(180deg, #{post.colors.color1} 0%, #{post.colors.color3} 100%); background-size: cover; background-position: 50% 10%;">
                            <div class="grid justify-items-stretch inline-grid grid-cols-10 w-full">
                                {#if post.banner?.backendValue == 'New'}
                                <span class="justify-self-start rounded-lg bg-yellow-300 m-2 px-2 py-1 text-lg font-bold text-black">มาใหม่!</span>
                                {:else if post.regularPrice-post.finalPrice > 0}
                                <span class="justify-self-start col-span-3 rounded-lg bg-white m-2 px-2 py-1 text-lg max-sm:text-sm truncate font-bold text-black">ลด {formatPrice(post.regularPrice-post.finalPrice)}</span>
                                <span class="justify-self-end col-span-7 rounded-lg bg-white m-2 px-2 py-1 text-lg max-sm:text-sm font-bold text-black">ออก {thaiDateAndShortYear(post.outDate)}</span>
                                {:else}
                                <span class="justify-self-end col-span-10 rounded-lg bg-white m-2 px-2 py-1 text-lg max-md:text-sm font-bold text-black">ออก {thaiDateShort(post.outDate)}</span>
                                {/if}
                            </div>
                            <div class="absolute inset-x-0 bottom-0 max-sm:py-1 py-4 rounded-b-lg backdrop-blur-md">
                                <span class="max-sm:text-sm ml-4">
                                    {post.bundle.name}
                                </span>
                                {#if post.regularPrice-post.finalPrice > 0}
                                <p class="max-sm:text-sm text-lg text-bold price-tooltip" title={priceTooltip(post.finalPrice)} data-tooltip={priceTooltip(post.finalPrice)}><img class="ml-4 w-[25px] inline" src={currencyIcon} />{formatPrice(post.finalPrice)} <spin class="inline line-through">{formatPrice(post.regularPrice)}</spin></p>
                                {:else}
                                <p class="max-sm:text-sm text-lg text-bold price-tooltip" title={priceTooltip(post.finalPrice)} data-tooltip={priceTooltip(post.finalPrice)}><img class="ml-4 w-[25px] inline" src={currencyIcon} />{formatPrice(post.finalPrice)}</p>
                                {/if}
                            </div>
                        </a>
                    {/if}
                {:else if post.tileSize == 'Size_2_x_1'}
                    {#if post.colors.color2}
                        <a class="relative col-span-2 max-md:aspect-[1/1] aspect-[1/.76] rounded-lg h-full w-full" href={post.webURL} style="background-image: url(https://img.gs/fhcphvsghs/quality=low/{post.bundle.image}), linear-gradient(180deg, #{post.colors.color1} 0%, #{post.colors.color2} 50%, #{post.colors.color3} 100%); background-size: cover; background-position: 50% 10%;">
                            <div class="grid justify-items-stretch inline-grid grid-cols-2 w-full">
                                {#if post.regularPrice-post.finalPrice > 0}
                                <span class="justify-self-start rounded-lg bg-white m-2 px-2 py-1 max-md:hidden text-lg truncate font-bold text-black">ลด {formatPrice(post.regularPrice-post.finalPrice)}</span>
                                <span class="justify-self-start rounded-lg bg-white m-2 px-2 py-1 text-sm md:hidden truncate font-bold text-black">ลด {formatPrice(post.regularPrice-post.finalPrice)}</span>
                                <span class="justify-self-end rounded-lg bg-white m-2 px-2 py-1 text-sm md:text-lg xl:hidden truncate font-bold text-black">ออก {thaiDateAndShortYear(post.outDate)}</span>
                                <span class="justify-self-end rounded-lg bg-white m-2 px-2 py-1 max-xl:hidden text-lg truncate font-bold text-black">อยู่จนถึงวันที่ {thaiDate(post.outDate)}</span>
                                {:else}
                                <span class="justify-self-end col-span-2 rounded-lg bg-white m-2 px-2 py-1 max-md:text-sm md:hidden text-lg font-bold text-black">ออก {thaiDateAndShortYear(post.outDate)}</span>
                                <span class="justify-self-end col-span-2 rounded-lg bg-white m-2 px-2 py-1 max-md:hidden lg:text-lg font-bold text-black">อยู่จนถึงวันที่ {thaiDate(post.outDate)}</span>
                                {/if}
                            </div>
                            <div class="absolute inset-x-0 bottom-0 max-sm:py-1 py-4 rounded-b-lg backdrop-blur-md">
                                <span class="max-sm:text-sm ml-4">
                                    {post.bundle.name}
                                </span>
                                {#if post.regularPrice-post.finalPrice > 0}
                                <p class="max-sm:text-sm text-lg text-bold price-tooltip" title={priceTooltip(post.finalPrice)} data-tooltip={priceTooltip(post.finalPrice)}><img class="ml-4 w-[25px] inline" src={currencyIcon} />{formatPrice(post.finalPrice)} <spin class="inline line-through">{formatPrice(post.regularPrice)}</spin></p>
                                {:else}
                                <p class="max-sm:text-sm text-lg text-bold price-tooltip" title={priceTooltip(post.finalPrice)} data-tooltip={priceTooltip(post.finalPrice)}><img class="ml-4 w-[25px] inline" src={currencyIcon} />{formatPrice(post.finalPrice)}</p>
                                {/if}
                            </div>
                        </a>
                    {:else}
                        <a class="relative col-span-2 max-md:aspect-[1/1] aspect-[1/.76] rounded-lg h-full w-full" href={post.webURL} style="background-image: url(https://img.gs/fhcphvsghs/quality=low/{post.bundle.image}), linear-gradient(180deg, #{post.colors.color1} 0%, #{post.colors.color3} 100%); background-size: cover; background-position: 50% 10%;">
                            <div class="grid justify-items-stretch inline-grid grid-cols-2 w-full">
                                {#if post.regularPrice-post.finalPrice > 0}
                                <span class="justify-self-start rounded-lg bg-white m-2 px-2 py-1 max-md:hidden text-lg truncate font-bold text-black">ลด {formatPrice(post.regularPrice-post.finalPrice)}</span>
                                <span class="justify-self-start rounded-lg bg-white m-2 px-2 py-1 text-sm md:hidden truncate font-bold text-black">ลด {formatPrice(post.regularPrice-post.finalPrice)}</span>
                                <span class="justify-self-end rounded-lg bg-white m-2 px-2 py-1 text-sm md:text-lg xl:hidden truncate font-bold text-black">ออก {thaiDateAndShortYear(post.outDate)}</span>
                                <span class="justify-self-end rounded-lg bg-white m-2 px-2 py-1 max-xl:hidden text-lg truncate font-bold text-black">อยู่จนถึงวันที่ {thaiDate(post.outDate)}</span>
                                {:else}
                                <span class="justify-self-end col-span-2 rounded-lg bg-white m-2 px-2 py-1 max-md:text-sm md:hidden text-lg font-bold text-black">ออก {thaiDateAndShortYear(post.outDate)}</span>
                                <span class="justify-self-end col-span-2 rounded-lg bg-white m-2 px-2 py-1 max-md:hidden lg:text-lg font-bold text-black">อยู่จนถึงวันที่ {thaiDate(post.outDate)}</span>
                                {/if}
                            </div>
                            <div class="absolute inset-x-0 bottom-0 max-sm:py-1 py-4 rounded-b-lg backdrop-blur-md">
                                <span class="max-sm:text-sm text-ellipsis ml-4">
                                    {post.bundle.name}
                                </span>
                                {#if post.regularPrice-post.finalPrice > 0}
                                <p class="max-sm:text-sm text-lg text-bold price-tooltip" title={priceTooltip(post.finalPrice)} data-tooltip={priceTooltip(post.finalPrice)}><img class="ml-4 w-[25px] inline" src={currencyIcon} />{formatPrice(post.finalPrice)} <spin class="inline line-through">{formatPrice(post.regularPrice)}</spin></p>
                                {:else}
                                <p class="max-sm:text-sm text-lg text-bold price-tooltip" title={priceTooltip(post.finalPrice)} data-tooltip={priceTooltip(post.finalPrice)}><img class="ml-4 w-[25px] inline" src={currencyIcon} />{formatPrice(post.finalPrice)}</p>
                                {/if}
                            </div>
                        </a>
                    {/if}
                {:else if post.tileSize == 'Size_3_x_1'}
                    {#if post.colors.color2}
                        <a class="relative max-md:col-span-2 col-span-3 max-md:aspect-[1/1] aspect-[1/.516] rounded-lg" href={post.webURL} style="background-image: url(https://img.gs/fhcphvsghs/quality=low/{post.bundle.image}), linear-gradient(180deg, #{post.colors.color1} 0%, #{post.colors.color2} 50%, #{post.colors.color3} 100%); background-size: cover; background-position: 50% {post.cars ? '50' : '10'}%;">
                            <div class="grid justify-items-stretch inline-grid grid-cols-2 w-full">
                                {#if post.regularPrice-post.finalPrice > 0}
                                <span class="justify-self-start rounded-lg bg-white m-2 px-2 py-1 max-md:hidden text-lg truncate font-bold text-black">ลด {formatPrice(post.regularPrice-post.finalPrice)}</span>
                                <span class="justify-self-start rounded-lg bg-white m-2 px-2 py-1 md:hidden text-sm truncate font-bold text-black">ลด {formatPrice(post.regularPrice-post.finalPrice)}</span>
                                <span class="justify-self-end rounded-lg bg-white m-2 px-2 py-1 max-md:hidden text-lg truncate font-bold text-black">อยู่จนถึงวันที่ {thaiDate(post.outDate)}</span>
                                <span class="justify-self-end rounded-lg bg-white m-2 px-2 py-1 md:hidden text-sm truncate font-bold text-black">ออก {thaiDateAndShortYear(post.outDate)}</span>
                                {:else}
                                <span class="justify-self-end col-span-2 rounded-lg bg-white m-2 px-2 py-1 max-md:hidden text-lg font-bold text-black">อยู่จนถึงวันที่ {thaiDate(post.outDate)}</span>
                                <span class="justify-self-end col-span-2 rounded-lg bg-white m-2 px-2 py-1 md:hidden text-sm font-bold text-black">ออก {thaiDateAndShortYear(post.outDate)}</span>
                                {/if}
                            </div>
                            <div class="absolute inset-x-0 bottom-0 max-sm:py-1 py-4 rounded-b-lg backdrop-blur-md max-sm:text-sm">
                                <span class="ml-4">
                                    {post.bundle.name}
                                </span>
                                {#if post.regularPrice-post.finalPrice > 0}
                                <p class="text-lg text-bold price-tooltip" title={priceTooltip(post.finalPrice)} data-tooltip={priceTooltip(post.finalPrice)}><img class="ml-4 w-[25px] inline" src={currencyIcon} />{formatPrice(post.finalPrice)} <spin class="inline line-through">{formatPrice(post.regularPrice)}</spin></p>
                                {:else}
                                <p class="text-lg text-bold price-tooltip" title={priceTooltip(post.finalPrice)} data-tooltip={priceTooltip(post.finalPrice)}><img class="ml-4 w-[25px] inline" src={currencyIcon} />{formatPrice(post.finalPrice)}</p>
                                {/if}
                            </div>
                        </a>
                    {:else}
                        <a class="relative max-md:col-span-2 col-span-3 max-md:aspect-[1/1] aspect-[1/.516] rounded-lg" href={post.webURL} style="background-image: url(https://img.gs/fhcphvsghs/quality=low/{post.bundle.image}), linear-gradient(180deg, #{post.colors.color1} 0%, #{post.colors.color3} 100%); background-size: cover; background-position: 50% {post.cars ? '50' : '10'}%;">
                            <div class="grid justify-items-stretch inline-grid grid-cols-2 w-full">
                                {#if post.regularPrice-post.finalPrice > 0}
                                <span class="justify-self-start rounded-lg bg-white m-2 px-2 py-1 max-md:hidden text-lg truncate font-bold text-black">ลด {formatPrice(post.regularPrice-post.finalPrice)}</span>
                                <span class="justify-self-start rounded-lg bg-white m-2 px-2 py-1 md:hidden text-sm truncate font-bold text-black">ลด {formatPrice(post.regularPrice-post.finalPrice)}</span>
                                <span class="justify-self-end rounded-lg bg-white m-2 px-2 py-1 max-md:hidden text-lg truncate font-bold text-black">อยู่จนถึงวันที่ {thaiDate(post.outDate)}</span>
                                <span class="justify-self-end rounded-lg bg-white m-2 px-2 py-1 md:hidden text-sm truncate font-bold text-black">ออก {thaiDateAndShortYear(post.outDate)}</span>
                                {:else}
                                <span class="justify-self-end col-span-2 rounded-lg bg-white m-2 px-2 py-1 max-md:hidden text-lg font-bold text-black">อยู่จนถึงวันที่ {thaiDate(post.outDate)}</span>
                                <span class="justify-self-end col-span-2 rounded-lg bg-white m-2 px-2 py-1 md:hidden text-sm font-bold text-black">ออก {thaiDateAndShortYear(post.outDate)}</span>
                                {/if}
                            </div>
                            <div class="absolute inset-x-0 bottom-0 max-sm:py-1 py-4 rounded-b-lg backdrop-blur-md max-sm:text-sm">
                                <span class="ml-4">
                                    {post.bundle.name}
                                </span>
                                {#if post.regularPrice-post.finalPrice > 0}
                                <p class="max-sm:text-sm text-lg text-bold price-tooltip" title={priceTooltip(post.finalPrice)} data-tooltip={priceTooltip(post.finalPrice)}><img class="ml-4 w-[25px] inline" src={currencyIcon} />{formatPrice(post.finalPrice)} <spin class="inline line-through">{formatPrice(post.regularPrice)}</spin></p>
                                {:else}
                                <p class="max-sm:text-sm text-lg text-bold price-tooltip" title={priceTooltip(post.finalPrice)} data-tooltip={priceTooltip(post.finalPrice)}><img class="ml-4 w-[25px] inline" src={currencyIcon} />{formatPrice(post.finalPrice)}</p>
                                {/if}
                            </div>
                        </a>
                    {/if}
                {:else}
                    {#if post.colors.color2}
                        <a class="relative col-span-2 md:col-span-4 w-full rounded-lg" href={post.webURL}>
                            <div class="max-sm:hidden absolute z-10 inset-x-0 top-0 grid justify-items-stretch inline-grid grid-cols-2 w-full">
                                <span class="justify-self-start rounded-lg bg-white m-2 px-2 py-1 text-sm md:text-lg truncate font-bold text-black">ลด {formatPrice(post.regularPrice-post.finalPrice)}</span>
                                <span class="justify-self-end max-md:hidden rounded-lg bg-white m-2 px-2 py-1 text-lg truncate font-bold text-black">อยู่จนถึงวันที่ {thaiDate(post.outDate)}</span>
                                <span class="justify-self-end md:hidden rounded-lg bg-white m-2 px-2 py-1 text-sm truncate font-bold text-black">ออก {thaiDateShort(post.outDate)}</span>
                            </div>
                            <Carousel let:loaded autoplay dots={false} arrows={false} swiping={false} pauseOnFocus>
                                {#each post.newDisplayAsset.renderImages as bgimage}
                                    <div class="aspect-[1/1] md:aspect-[1/.38625] rounded-lg" style="background-image: url(https://img.gs/fhcphvsghs/quality=low/{bgimage.image}), linear-gradient(180deg, #{post.colors.color1} 0%, #{post.colors.color2} 50%, #{post.colors.color3} 100%); background-size: cover; background-position: 50% 10%;">
                                    </div>
                                    <!-- <div class="relative aspect-[1/1] md:aspect-[1/.38625] rounded-lg"
                                        style="background: linear-gradient(180deg, #{post.colors.color1} 0%, #{post.colors.color2} 50%, #{post.colors.color3} 100%);">

                                        <img
                                            src="https://img.gs/fhcphvsghs/quality=low/{bgimage.image}"
                                            alt=""
                                            class="absolute bottom-0 left-0 right-0 w-full"
                                            style="height: auto; top: auto;"
                                        />
                                    </div> -->
                                {/each}
                            </Carousel>
                            <div class="absolute inset-x-0 bottom-0 max-md:py-1 py-4 rounded-b-lg backdrop-blur-md">
                                <span class="max-sm:text-sm ml-4">
                                    {post.bundle.name}
                                </span>
                                <p class="max-sm:text-sm text-lg text-bold price-tooltip" title={priceTooltip(post.finalPrice)} data-tooltip={priceTooltip(post.finalPrice)}><img class="ml-4 w-[25px] inline" src={currencyIcon} />{formatPrice(post.finalPrice)} <spin class="inline line-through">{formatPrice(post.regularPrice)}</spin></p>
                            </div>
                        </a>
                        <!--div class="relative col-span-4 aspect-[1/.38625] rounded-lg" style="background-image: url({post.bundle.image}), linear-gradient(180deg, #{post.colors.color1} 0%, #{post.colors.color2} 50%, #{post.colors.color3} 100%); background-size: cover; background-position: 50% 10%;">
                            <div class="grid justify-items-stretch inline-grid grid-cols-2 w-full">
                                <span class="justify-self-start rounded-lg bg-white m-2 px-2 py-1 text-lg font-bold text-black">ลด {formatPrice(post.regularPrice-post.finalPrice)}</span>
                                <span class="justify-self-end rounded-lg bg-white m-2 px-2 py-1 text-lg font-bold text-black">อยู่จนถึงวันที่ {thaiDate(post.outDate)}</span>
                            </div>
                            <div class="absolute inset-x-0 bottom-0 py-4 rounded-b-lg backdrop-blur-md">
                                <span class="ml-4">
                                    {post.bundle.name}
                                </span>
                                <p class="text-lg text-bold price-tooltip" title={priceTooltip(post.finalPrice)} data-tooltip={priceTooltip(post.finalPrice)}><img class="ml-4 w-[25px] inline" src={currencyIcon} />{formatPrice(post.finalPrice)} <spin class="inline line-through">{formatPrice(post.regularPrice)}</spin></p>
                            </div>
                        </div-->
                    {:else}
                        <a class="relative col-span-2 md:col-span-4 w-full rounded-lg" href={post.webURL}>
                            <div class="max-sm:hidden absolute z-10 inset-x-0 top-0 grid justify-items-stretch inline-grid grid-cols-2 w-full">
                                {#if post.banner?.backendValue == 'New'}
                                    <span class="justify-self-start rounded-lg bg-yellow-300 m-2 px-2 py-1 text-sm md:text-lg font-bold text-black">มาใหม่!</span>
                                {:else}
                                    <span class="justify-self-start rounded-lg bg-white m-2 px-2 py-1 text-sm md:text-lg truncate font-bold text-black">ลด {formatPrice(post.regularPrice-post.finalPrice)}</span>
                                {/if}
                                <span class="justify-self-end max-md:hidden rounded-lg bg-white m-2 px-2 py-1 text-lg truncate font-bold text-black">อยู่จนถึงวันที่ {thaiDate(post.outDate)}</span>
                                <span class="justify-self-end md:hidden rounded-lg bg-white m-2 px-2 py-1 text-sm truncate font-bold text-black">ออก {thaiDateShort(post.outDate)}</span>
                            </div>
                            <Carousel let:loaded autoplay dots={false} arrows={false} swiping={false} pauseOnFocus>
                                {#each post.newDisplayAsset.renderImages as bgimage}
                                    <div class="aspect-[1/1] md:aspect-[1/.38625] rounded-lg" style="background-image: url(https://img.gs/fhcphvsghs/quality=low/{bgimage.image}), linear-gradient(180deg, #{post.colors.color1} 0%, #{post.colors.color3} 100%); background-size: cover; background-position: 50% 10%;">
                                    </div>
                                    <!-- <div class="relative aspect-[1/1] md:aspect-[1/.38625] rounded-lg"
                                        style="background: linear-gradient(180deg, #{post.colors.color1} 0%, #{post.colors.color3} 100%);">

                                        <img
                                            src="https://img.gs/fhcphvsghs/quality=low/{bgimage.image}"
                                            alt=""
                                            class="absolute bottom-0 left-0 right-0 w-full"
                                            style="height: auto; top: auto;"
                                        />
                                    </div> -->
                                {/each}
                            </Carousel>
                            <div class="absolute inset-x-0 bottom-0 max-md:py-1 py-4 rounded-b-lg backdrop-blur-md">
                                <span class="max-sm:text-sm ml-4">
                                    {post.bundle.name}
                                </span>
                                <!--p class="max-sm:text-sm text-lg text-bold"><img class="ml-4 w-[25px] inline" src={currencyIcon} title={priceTooltip(post.finalPrice)} />{formatPrice(post.finalPrice)} <spin class="inline line-through">{formatPrice(post.regularPrice)}</spin></p-->
                                {#if post.regularPrice-post.finalPrice > 0}
                                    <p class="text-sm md:text-lg text-bold price-tooltip" title={priceTooltip(post.finalPrice)} data-tooltip={priceTooltip(post.finalPrice)}><img class="ml-4 w-[25px] inline" src={currencyIcon} />{formatPrice(post.finalPrice)} <spin class="inline line-through">{formatPrice(post.regularPrice)}</spin></p>
                                {:else}
                                    <p class="text-sm md:text-lg text-bold price-tooltip" title={priceTooltip(post.finalPrice)} data-tooltip={priceTooltip(post.finalPrice)}><img class="ml-4 w-[25px] inline" src={currencyIcon} />{formatPrice(post.finalPrice)}</p>
                                {/if}
                            </div>
                        </a>
                        <!--div class="relative col-span-4 aspect-[1/.38625] rounded-lg" style="background-image: url({post.bundle.image}), linear-gradient(180deg, #{post.colors.color1} 0%, #{post.colors.color3} 100%); background-size: cover; background-position: 50% 10%;">
                            <div class="grid justify-items-stretch inline-grid grid-cols-2 w-full">
                                <span class="justify-self-start rounded-lg bg-white m-2 px-2 py-1 text-lg font-bold text-black">ลด {formatPrice(post.regularPrice-post.finalPrice)}</span>
                                <span class="justify-self-end rounded-lg bg-white m-2 px-2 py-1 text-lg font-bold text-black">อยู่จนถึงวันที่ {thaiDate(post.outDate)}</span>
                            </div>
                            <div class="absolute inset-x-0 bottom-0 py-4 rounded-b-lg backdrop-blur-md">
                                <span class="ml-4">
                                    {post.bundle.name}
                                </span>
                                <p class="text-lg text-bold price-tooltip" title={priceTooltip(post.finalPrice)} data-tooltip={priceTooltip(post.finalPrice)}><img class="ml-4 w-[25px] inline" src={currencyIcon} />{formatPrice(post.finalPrice)} <spin class="inline line-through">{formatPrice(post.regularPrice)}</spin></p>
                            </div>
                        </div-->
                    {/if}
                {/if}
            {:else}
                {#if post.newDisplayAsset}
                    {#if post.tileSize == 'Size_2_x_1'}
                        {#if post.colors.color2}
                            <a class="relative col-span-2 aspect-[1/1] md:aspect-[1/.76] rounded-lg h-full w-full" href={post.webURL} style="background-image: url({post.brItems && innerWidth < 768 ? post.brItems[0].type.value == 'outfit' ? 'https://img.gs/fhcphvsghs/250x250,crop=0.5x0.2,quality=low/https://img.gs/fhcphvsghs/500x250,crop=top,quality=low/' : '' : ''}{post.newDisplayAsset.renderImages[0].image}), linear-gradient(180deg, #{post.colors.color1} 0%, #{post.colors.color2} 50%, #{post.colors.color3} 100%); background-size: cover; background-position: 50% 10%;">
                                <div class="grid justify-items-stretch inline-grid grid-cols-3 w-full">
                                    {#if post.banner?.backendValue == 'New'}
                                    <span class="justify-self-start max-sm:text-sm max-sm:truncate rounded-lg bg-yellow-300 m-2 px-2 py-1 md:text-lg font-bold text-black">มาใหม่!</span>
                                    <span class="justify-self-end max-md:hidden col-span-2 rounded-lg bg-white m-2 px-2 py-1 text-lg font-bold text-black">อยู่จนถึงวันที่ {thaiDate(post.outDate)}</span>
                                    <span class="justify-self-end col-span-2 md:hidden rounded-lg bg-white m-2 px-2 py-1 text-sm truncate font-bold text-black">ออก {thaiDateShort(post.outDate)}</span>
                                    {:else}
                                    <span class="justify-self-end max-md:hidden col-span-3 rounded-lg bg-white m-2 px-2 py-1 lg:text-lg font-bold text-black">อยู่จนถึงวันที่ {thaiDate(post.outDate)}</span>
                                    <span class="justify-self-end col-span-3 md:hidden rounded-lg bg-white m-2 px-2 py-1 text-sm truncate font-bold text-black">ออก {thaiDateShort(post.outDate)}</span>
                                    {/if}
                                </div>
                                <div class="absolute inset-x-0 bottom-0 max-md:py-1 py-4 rounded-b-lg backdrop-blur-md">
                                    <span class="max-md:text-sm ml-4">
                                        {#if post.brItems}
                                            {post.brItems[0].name}
                                        {/if}
                                        {#if post.instruments}
                                            {post.instruments[0].name}
                                        {/if}
                                    </span>
                                    <p class="max-md:text-sm text-lg text-bold price-tooltip" title={priceTooltip(post.finalPrice)} data-tooltip={priceTooltip(post.finalPrice)}><img class="ml-4 w-[25px] inline" src={currencyIcon} />{formatPrice(post.finalPrice)}</p>
                                </div>
                            </a>
                        {:else}
                            <a class="relative col-span-2 aspect-[1/1] md:aspect-[1/.76] rounded-lg h-full w-full" href={post.webURL} style="background-image: url({post.brItems && innerWidth < 768 ? post.brItems[0].type.value == 'outfit' ? 'https://img.gs/fhcphvsghs/250x250,crop=0.5x0.2,quality=low/https://img.gs/fhcphvsghs/500x250,crop=top,quality=low/' : '' : ''}{post.newDisplayAsset.renderImages[0].image}), linear-gradient(180deg, #{post.colors.color1} 0%, #{post.colors.color3} 100%); background-size: cover; background-position: 50% 10%;">
                                <div class="grid justify-items-stretch inline-grid grid-cols-3 w-full">
                                    {#if post.banner?.backendValue == 'New'}
                                    <span class="justify-self-start max-sm:text-sm max-sm:truncate rounded-lg bg-yellow-300 m-2 px-2 py-1 md:text-lg font-bold text-black">มาใหม่!</span>
                                    <span class="justify-self-end max-md:hidden col-span-2 rounded-lg bg-white m-2 px-2 py-1 text-lg font-bold text-black">อยู่จนถึงวันที่ {thaiDate(post.outDate)}</span>
                                    <span class="justify-self-end col-span-2 md:hidden rounded-lg bg-white m-2 px-2 py-1 text-sm truncate font-bold text-black">ออก {thaiDateShort(post.outDate)}</span>
                                    {:else}
                                    <span class="justify-self-end max-md:hidden col-span-3 rounded-lg bg-white m-2 px-2 py-1 lg:text-lg font-bold text-black">อยู่จนถึงวันที่ {thaiDate(post.outDate)}</span>
                                    <span class="justify-self-end col-span-3 md:hidden rounded-lg bg-white m-2 px-2 py-1 text-sm truncate font-bold text-black">ออก {thaiDateShort(post.outDate)}</span>
                                    {/if}
                                </div>
                                <div class="absolute inset-x-0 bottom-0 max-md:py-1 py-4 rounded-b-lg backdrop-blur-md">
                                    <span class="max-md:text-sm ml-4">
                                        {#if post.brItems}
                                            {post.brItems[0].name}
                                        {/if}
                                        {#if post.instruments}
                                            {post.instruments[0].name}
                                        {/if}
                                    </span>
                                    <p class="max-md:text-sm text-lg text-bold price-tooltip" title={priceTooltip(post.finalPrice)} data-tooltip={priceTooltip(post.finalPrice)}><img class="ml-4 w-[25px] inline" src={currencyIcon} />{formatPrice(post.finalPrice)}</p>
                                </div>
                            </a>
                        {/if}
                    {:else if post.tileSize == 'Size_3_x_1'}
                        {#if post.colors.color2}
                            <a class="relative max-md:col-span-2 col-span-3 max-md:aspect-[1/1] aspect-[1/.516] rounded-lg" href={post.webURL} style="background-image: url(https://img.gs/fhcphvsghs/quality=low/{post.newDisplayAsset.renderImages[0].image}), linear-gradient(180deg, #{post.colors.color1} 0%, #{post.colors.color2} 50%, #{post.colors.color3} 100%); background-size: cover; background-position: 50% {post.cars ? '10' : '10'}%;">
                                <div class="grid justify-items-stretch inline-grid grid-cols-2 w-full">
                                    {#if post.regularPrice-post.finalPrice > 0}
                                    <span class="justify-self-start rounded-lg bg-white m-2 px-2 py-1 max-md:hidden text-lg truncate font-bold text-black">ลด {formatPrice(post.regularPrice-post.finalPrice)}</span>
                                    <span class="justify-self-start rounded-lg bg-white m-2 px-2 py-1 md:hidden text-sm truncate font-bold text-black">ลด {formatPrice(post.regularPrice-post.finalPrice)}</span>
                                    <span class="justify-self-end rounded-lg bg-white m-2 px-2 py-1 max-md:hidden text-lg truncate font-bold text-black">อยู่จนถึงวันที่ {thaiDate(post.outDate)}</span>
                                    <span class="justify-self-end rounded-lg bg-white m-2 px-2 py-1 md:hidden text-sm truncate font-bold text-black">ออก {thaiDateAndShortYear(post.outDate)}</span>
                                    {:else}
                                    <span class="justify-self-end col-span-2 rounded-lg bg-white m-2 px-2 py-1 max-md:hidden text-lg font-bold text-black">อยู่จนถึงวันที่ {thaiDate(post.outDate)}</span>
                                    <span class="justify-self-end col-span-2 rounded-lg bg-white m-2 px-2 py-1 md:hidden text-sm font-bold text-black">ออก {thaiDateAndShortYear(post.outDate)}</span>
                                    {/if}
                                </div>
                                <div class="absolute inset-x-0 bottom-0 max-sm:py-1 py-4 rounded-b-lg backdrop-blur-md max-sm:text-sm">
                                    <span class="ml-4">
                                        {#if post.brItems}
                                            {post.brItems[0].name}
                                        {/if}
                                        {#if post.instruments}
                                            {post.instruments[0].name}
                                        {/if}
                                        {#if post.cars}
                                            {post.cars[0].name}
                                        {/if}
                                    </span>
                                    {#if post.regularPrice-post.finalPrice > 0}
                                    <p class="text-lg text-bold price-tooltip" title={priceTooltip(post.finalPrice)} data-tooltip={priceTooltip(post.finalPrice)}><img class="ml-4 w-[25px] inline" src={currencyIcon} />{formatPrice(post.finalPrice)} <spin class="inline line-through">{formatPrice(post.regularPrice)}</spin></p>
                                    {:else}
                                    <p class="text-lg text-bold price-tooltip" title={priceTooltip(post.finalPrice)} data-tooltip={priceTooltip(post.finalPrice)}><img class="ml-4 w-[25px] inline" src={currencyIcon} />{formatPrice(post.finalPrice)}</p>
                                    {/if}
                                </div>
                            </a>
                        {:else}
                            <a class="relative max-md:col-span-2 col-span-3 max-md:aspect-[1/1] aspect-[1/.516] rounded-lg" href={post.webURL} style="background-image: url(https://img.gs/fhcphvsghs/quality=low/{post.newDisplayAsset.renderImages[0].image}), linear-gradient(180deg, #{post.colors.color1} 0%, #{post.colors.color3} 100%); background-size: cover; background-position: 50% {post.cars ? '50' : '10'}%;">
                                <div class="grid justify-items-stretch inline-grid grid-cols-2 w-full">
                                    {#if post.regularPrice-post.finalPrice > 0}
                                    <span class="justify-self-start rounded-lg bg-white m-2 px-2 py-1 max-md:hidden text-lg truncate font-bold text-black">ลด {formatPrice(post.regularPrice-post.finalPrice)}</span>
                                    <span class="justify-self-start rounded-lg bg-white m-2 px-2 py-1 md:hidden text-sm truncate font-bold text-black">ลด {formatPrice(post.regularPrice-post.finalPrice)}</span>
                                    <span class="justify-self-end rounded-lg bg-white m-2 px-2 py-1 max-md:hidden text-lg truncate font-bold text-black">อยู่จนถึงวันที่ {thaiDate(post.outDate)}</span>
                                    <span class="justify-self-end rounded-lg bg-white m-2 px-2 py-1 md:hidden text-sm truncate font-bold text-black">ออก {thaiDateAndShortYear(post.outDate)}</span>
                                    {:else}
                                    <span class="justify-self-end col-span-2 rounded-lg bg-white m-2 px-2 py-1 max-md:hidden text-lg font-bold text-black">อยู่จนถึงวันที่ {thaiDate(post.outDate)}</span>
                                    <span class="justify-self-end col-span-2 rounded-lg bg-white m-2 px-2 py-1 md:hidden text-sm font-bold text-black">ออก {thaiDateAndShortYear(post.outDate)}</span>
                                    {/if}
                                </div>
                                <div class="absolute inset-x-0 bottom-0 max-sm:py-1 py-4 rounded-b-lg backdrop-blur-md max-sm:text-sm">
                                    <span class="ml-4">
                                        {#if post.brItems}
                                            {post.brItems[0].name}
                                        {/if}
                                        {#if post.instruments}
                                            {post.instruments[0].name}
                                        {/if}
                                        {#if post.cars}
                                            {post.cars[0].name}
                                        {/if}
                                    </span>
                                    {#if post.regularPrice-post.finalPrice > 0}
                                    <p class="max-sm:text-sm text-lg text-bold price-tooltip" title={priceTooltip(post.finalPrice)} data-tooltip={priceTooltip(post.finalPrice)}><img class="ml-4 w-[25px] inline" src={currencyIcon} />{formatPrice(post.finalPrice)} <spin class="inline line-through">{formatPrice(post.regularPrice)}</spin></p>
                                    {:else}
                                    <p class="max-sm:text-sm text-lg text-bold price-tooltip" title={priceTooltip(post.finalPrice)} data-tooltip={priceTooltip(post.finalPrice)}><img class="ml-4 w-[25px] inline" src={currencyIcon} />{formatPrice(post.finalPrice)}</p>
                                    {/if}
                                </div>
                            </a>
                        {/if}
                    {:else}
                        {#if post.colors.color2}
                            <a class="relative h-full rounded-lg max-md:col-span-2 aspect-[1/1] md:aspect-[.627]" href={post.webURL} style="background-image: url({post.brItems && innerWidth < 768 ? post.brItems[0].type.value == 'outfit' ? 'https://img.gs/fhcphvsghs/250x250,crop=0.5x0.2,quality=low/https://img.gs/fhcphvsghs/500x250,crop=top,quality=low/' : 'https://img.gs/fhcphvsghs/quality=low/' : 'https://img.gs/fhcphvsghs/quality=low/'}{post.newDisplayAsset.renderImages[0].image}), linear-gradient(180deg, #{post.colors.color1} 0%, #{post.colors.color2} 50%, #{post.colors.color3} 100%); background-size: cover; background-position: 50% 10%;">
                                <div class="absolute z-10 inset-x-0 top-0 grid justify-items-stretch inline-grid grid-cols-10 w-full">
                                    {#if post.banner?.backendValue == 'New'}
                                    <span class="justify-self-start col-span-3 rounded-lg bg-yellow-300 m-2 px-2 py-1 text-sm lg:text-lg truncate font-bold text-black">มาใหม่!</span>
                                    <span class="justify-self-end col-span-7 rounded-lg bg-white m-2 px-2 py-1 text-sm lg:hidden truncate font-bold text-black">ออก {thaiDateAndShortYear(post.outDate)}</span>
                                    <span class="justify-self-end col-span-7 rounded-lg bg-white m-2 px-2 py-1 text-sm md:text-lg max-lg:hidden truncate font-bold text-black">ออก {thaiDateShort(post.outDate)}</span>
                                    {:else}
                                    <span class="justify-self-end col-span-10 rounded-lg bg-white m-2 px-2 py-1 text-sm md:text-lg font-bold text-black">ออก {thaiDateShort(post.outDate)}</span>
                                    {/if}
                                </div>
                                <video autoplay muted loop class="min-w-full min-h-full object-cover object-top max-md:aspect-[1/1] rounded-lg">
                                    <source src={post.video} type="video/mp4">
                                    Your browser does not support HTML5 video.
                                </video>
                                <div class="absolute inset-x-0 bottom-0 max-md:py-1 py-4 rounded-b-lg backdrop-blur-md">
                                    <span class="max-md:text-sm ml-4">
                                        {#if post.brItems}
                                            {post.brItems[0].name}
                                        {/if}
                                        {#if post.instruments}
                                            {post.instruments[0].name}
                                        {/if}
                                        {#if post.legoKits}
                                            {post.legoKits[0].name}
                                        {/if}
                                    </span>
                                    <p class="max-md:text-sm text-lg text-bold price-tooltip" title={priceTooltip(post.finalPrice)} data-tooltip={priceTooltip(post.finalPrice)}><img class="ml-4 w-[25px] inline" src={currencyIcon} />{formatPrice(post.finalPrice)}</p>
                                </div>
                            </a>
                        {:else}
                            <div class="relative h-full rounded-lg max-md:col-span-2 aspect-[1/1] md:aspect-[.627]" style="background-image: url(https://img.gs/fhcphvsghs/quality=low/{post.newDisplayAsset.renderImages[0].image}), linear-gradient(180deg, #{post.colors.color1} 0%, #{post.colors.color3} 100%); background-size: cover; background-position: 50% 10%;">
                                <div class="absolute z-10 inset-x-0 top-0 grid justify-items-stretch inline-grid grid-cols-10 w-full">
                                    {#if post.banner?.backendValue == 'New'}
                                    <span class="justify-self-start col-span-3 rounded-lg bg-yellow-300 m-2 px-2 py-1 text-sm md:text-lg truncate font-bold text-black">มาใหม่!</span>
                                    <span class="justify-self-end col-span-7 rounded-lg bg-white m-2 px-2 py-1 text-sm md:text-lg truncate font-bold text-black">ออก {thaiDateShort(post.outDate)}</span>
                                    {:else}
                                    <span class="justify-self-end col-span-10 rounded-lg bg-white m-2 px-2 py-1 text-sm md:text-lg font-bold text-black">ออก {thaiDateShort(post.outDate)}</span>
                                    {/if}
                                </div>
                                <video autoplay muted loop class="min-w-full min-h-full object-cover object-top max-md:aspect-[1/1] rounded-lg">
                                    <source src={post.video} type="video/mp4">
                                    Your browser does not support HTML5 video.
                                </video>
                                <div class="absolute inset-x-0 bottom-0 max-md:py-1 py-4 rounded-b-lg backdrop-blur-md">
                                    <span class="max-md:text-sm ml-4">
                                        {#if post.brItems}
                                            {post.brItems[0].name}
                                        {/if}
                                        {#if post.instruments}
                                            {post.instruments[0].name}
                                        {/if}
                                        {#if post.legoKits}
                                            {post.legoKits[0].name}
                                        {/if}
                                    </span>
                                    <p class="max-md:text-sm text-lg text-bold price-tooltip" title={priceTooltip(post.finalPrice)} data-tooltip={priceTooltip(post.finalPrice)}><img class="ml-4 w-[25px] inline" src={currencyIcon} />{formatPrice(post.finalPrice)}</p>
                                </div>
                            </div>
                        {/if}
                    {/if}
                {:else}
                    {#if post.colors }
                        {#if post.colors.color2}
                            {#if post.tracks}
                                <div class="relative max-md:aspect-[1/1] max-md:col-span-2 h-full rounded-lg" style="background: linear-gradient(180deg, #{post.colors.color1} 0%, #{post.colors.color2} 50%, #{post.colors.color3} 100%); background-size: cover; background-position: top;">
                                    <div class="absolute grid justify-items-stretch inline-grid grid-cols-10 w-full">
                                        {#if post.banner?.backendValue == 'New'}
                                        <span class="justify-self-start col-span-3 rounded-lg bg-yellow-300 m-2 px-2 py-1 text-sm md:text-lg truncate font-bold text-black">มาใหม่!</span>
                                        <span class="justify-self-end col-span-7 rounded-lg bg-white m-2 px-2 py-1 text-sm md:text-lg truncate font-bold text-black">ออก {thaiDateShort(post.outDate)}</span>
                                        {:else}
                                        <span class="justify-self-end col-span-10 rounded-lg bg-white m-2 px-2 py-1 text-sm md:text-lg font-bold text-black">ออก {thaiDateShort(post.outDate)}</span>
                                        {/if}
                                    </div>
                                    <img class="rounded-lg p-2" src={post.tracks? post.tracks[0].albumArt : ""} alt={post.tracks?post.tracks[0].title: ""} />
                                    <div class="absolute inset-x-0 bottom-0 py-1 md:py-4 rounded-b-lg backdrop-blur-md">
                                        <span class="max-md:text-sm ml-4">
                                            {post.tracks?post.tracks[0].title: ""}
                                        </span>
                                        <p class="max-md:text-sm text-bold price-tooltip" title={priceTooltip(post.finalPrice)} data-tooltip={priceTooltip(post.finalPrice)}><img class="ml-4 w-[25px] inline" src={currencyIcon} />{formatPrice(post.finalPrice)}</p>
                                    </div>
                                </div>
                            {:else}
                                <div class="relative h-full rounded-lg max-md:col-span-2 aspect-[1/1] md:aspect-[.627]" style="background-image: url(https://img.gs/fhcphvsghs/quality=low/{post.instruments ? post.instruments[0].images.large : post.brItems ? post.brItems[0].images.icon : post.cars ? post.cars[0].images.small : ""}), linear-gradient(180deg, #{post.colors.color1} 0%, #{post.colors.color2} 50%, #{post.colors.color3} 100%); background-size: cover; background-position: 50% 10%;">
                                    <div class="absolute z-10 inset-x-0 top-0 grid justify-items-stretch inline-grid grid-cols-10 w-full">
                                        {#if post.banner?.backendValue == 'New'}
                                        <span class="justify-self-start col-span-3 rounded-lg bg-yellow-300 m-2 px-2 py-1 text-sm md:text-lg truncate font-bold text-black">มาใหม่!</span>
                                        <span class="justify-self-end col-span-7 rounded-lg bg-white m-2 px-2 py-1 text-sm md:text-lg truncate font-bold text-black">ออก {thaiDateShort(post.outDate)}</span>
                                        {:else}
                                        <span class="justify-self-end col-span-10 rounded-lg bg-white m-2 px-2 py-1 text-sm md:text-lg font-bold text-black">ออก {thaiDateShort(post.outDate)}</span>
                                        {/if}
                                    </div>
                                    <video autoplay muted loop class="min-w-full min-h-full object-cover object-top max-md:aspect-[1/1] rounded-lg">
                                        <source src={post.video} type="video/mp4">
                                        Your browser does not support HTML5 video.
                                    </video>
                                    <div class="absolute inset-x-0 bottom-0 max-md:py-1 py-4 rounded-b-lg backdrop-blur-md">
                                        <span class="max-md:text-sm ml-4">
                                            {#if post.brItems}
                                                {post.brItems[0].name}
                                            {/if}
                                            {#if post.instruments}
                                                {post.instruments[0].name}
                                            {/if}
                                            {#if post.legoKits}
                                                {post.legoKits[0].name}
                                            {/if}
                                        </span>
                                        <p class="max-md:text-sm text-lg text-bold price-tooltip" title={priceTooltip(post.finalPrice)} data-tooltip={priceTooltip(post.finalPrice)}><img class="ml-4 w-[25px] inline" src={currencyIcon} />{formatPrice(post.finalPrice)}</p>
                                    </div>
                                </div>
                            {/if}
                        {:else}
                            <!-- <div class="relative max-md:aspect-[1/1] max-md:col-span-2 h-full rounded-lg" style="background: linear-gradient(180deg, #{post.colors.color1} 0%, #{post.colors.color3} 100%); background-size: cover; background-position: top;">
                                {#if post.tracks}
                                    <div class="absolute grid justify-items-stretch inline-grid grid-cols-10 w-full">
                                        {#if post.banner?.backendValue == 'New'}
                                        <span class="justify-self-start col-span-3 rounded-lg bg-yellow-300 m-2 px-2 py-1 text-sm md:text-lg truncate font-bold text-black">มาใหม่!</span>
                                        <span class="justify-self-end col-span-7 rounded-lg bg-white m-2 px-2 py-1 text-sm md:text-lg truncate font-bold text-black">ออก {thaiDateShort(post.outDate)}</span>
                                        {:else}
                                        <span class="justify-self-end col-span-10 rounded-lg bg-white m-2 px-2 py-1 text-sm md:text-lg font-bold text-black">ออก {thaiDateShort(post.outDate)}</span>
                                        {/if}
                                    </div>
                                    <img class="rounded-lg p-2" src={post.tracks? post.tracks[0].albumArt : ""} alt={post.tracks?post.tracks[0].title: ""} />
                                    <div class="absolute inset-x-0 bottom-0 py-1 md:py-4 rounded-b-lg backdrop-blur-md">
                                        <span class="max-md:text-sm ml-4">
                                            {post.tracks?post.tracks[0].title: ""}
                                        </span>
                                        <p class="max-md:text-sm text-bold price-tooltip" title={priceTooltip(post.finalPrice)} data-tooltip={priceTooltip(post.finalPrice)}><img class="ml-4 w-[25px] inline" src={currencyIcon} />{formatPrice(post.finalPrice)}</p>
                                    </div>
                                {:else}
                                    <div class="absolute grid justify-items-stretch inline-grid grid-cols-10 w-full">
                                        {#if post.banner?.backendValue == 'New'}
                                        <span class="justify-self-start col-span-3 rounded-lg bg-yellow-300 m-2 px-2 py-1 text-sm md:text-lg truncate font-bold text-black">มาใหม่!</span>
                                        <span class="justify-self-end col-span-7 rounded-lg bg-white m-2 px-2 py-1 text-sm md:text-lg truncate font-bold text-black">ออก {thaiDateShort(post.outDate)}</span>
                                        {:else}
                                        <span class="justify-self-end col-span-10 rounded-lg bg-white m-2 px-2 py-1 text-sm md:text-lg font-bold text-black">ออก {thaiDateShort(post.outDate)}</span>
                                        {/if}
                                    </div>
                                    <img class="rounded-lg p-2" src={post.instruments[0].images.large} alt={post.instruments[0].name} />
                                    <div class="absolute inset-x-0 bottom-0 py-1 md:py-4 rounded-b-lg backdrop-blur-md">
                                        <span class="max-md:text-sm ml-4">
                                            {post.instruments[0].name}
                                        </span>
                                        <p class="max-md:text-sm text-bold price-tooltip" title={priceTooltip(post.finalPrice)} data-tooltip={priceTooltip(post.finalPrice)}><img class="ml-4 w-[25px] inline" src={currencyIcon} />{formatPrice(post.finalPrice)}</p>
                                    </div>
                                {/if}
                            </div> -->
                            {#if post.tracks}
                                <div class="relative max-md:aspect-[1/1] max-md:col-span-2 h-full rounded-lg" style="background: linear-gradient(180deg, #{post.colors.color1} 0%, #{post.colors.color3} 100%); background-size: cover; background-position: top;">
                                    <div class="absolute grid justify-items-stretch inline-grid grid-cols-10 w-full">
                                        {#if post.banner?.backendValue == 'New'}
                                        <span class="justify-self-start col-span-3 rounded-lg bg-yellow-300 m-2 px-2 py-1 text-sm md:text-lg truncate font-bold text-black">มาใหม่!</span>
                                        <span class="justify-self-end col-span-7 rounded-lg bg-white m-2 px-2 py-1 text-sm md:text-lg truncate font-bold text-black">ออก {thaiDateShort(post.outDate)}</span>
                                        {:else}
                                        <span class="justify-self-end col-span-10 rounded-lg bg-white m-2 px-2 py-1 text-sm md:text-lg font-bold text-black">ออก {thaiDateShort(post.outDate)}</span>
                                        {/if}
                                    </div>
                                    <img class="rounded-lg p-2" src={post.tracks? post.tracks[0].albumArt : ""} alt={post.tracks?post.tracks[0].title: ""} />
                                    <div class="absolute inset-x-0 bottom-0 py-1 md:py-4 rounded-b-lg backdrop-blur-md">
                                        <span class="max-md:text-sm ml-4">
                                            {post.tracks?post.tracks[0].title: ""}
                                        </span>
                                        <p class="max-md:text-sm text-bold price-tooltip" title={priceTooltip(post.finalPrice)} data-tooltip={priceTooltip(post.finalPrice)}><img class="ml-4 w-[25px] inline" src={currencyIcon} />{formatPrice(post.finalPrice)}</p>
                                    </div>
                                </div>
                            {:else}
                                <div class="relative h-full rounded-lg max-md:col-span-2 aspect-[1/1] md:aspect-[.627]" style="background-image: url(https://img.gs/fhcphvsghs/quality=low/{post.instruments ? post.instruments[0].images.large : post.brItems ? post.brItems[0].images.icon : post.cars ? post.cars[0].images.small : ""}), linear-gradient(180deg, #{post.colors.color1} 0%, #{post.colors.color3} 100%); background-size: cover; background-position: 50% 10%;">
                                    <div class="absolute z-10 inset-x-0 top-0 grid justify-items-stretch inline-grid grid-cols-10 w-full">
                                        {#if post.banner?.backendValue == 'New'}
                                        <span class="justify-self-start col-span-3 rounded-lg bg-yellow-300 m-2 px-2 py-1 text-sm md:text-lg truncate font-bold text-black">มาใหม่!</span>
                                        <span class="justify-self-end col-span-7 rounded-lg bg-white m-2 px-2 py-1 text-sm md:text-lg truncate font-bold text-black">ออก {thaiDateShort(post.outDate)}</span>
                                        {:else}
                                        <span class="justify-self-end col-span-10 rounded-lg bg-white m-2 px-2 py-1 text-sm md:text-lg font-bold text-black">ออก {thaiDateShort(post.outDate)}</span>
                                        {/if}
                                    </div>
                                    <video autoplay muted loop class="min-w-full min-h-full object-cover object-top max-md:aspect-[1/1] rounded-lg">
                                        <source src={post.video} type="video/mp4">
                                        Your browser does not support HTML5 video.
                                    </video>
                                    <div class="absolute inset-x-0 bottom-0 max-md:py-1 py-4 rounded-b-lg backdrop-blur-md">
                                        <span class="max-md:text-sm ml-4">
                                            {#if post.brItems}
                                                {post.brItems[0].name}
                                            {/if}
                                            {#if post.instruments}
                                                {post.instruments[0].name}
                                            {/if}
                                            {#if post.legoKits}
                                                {post.legoKits[0].name}
                                            {/if}
                                        </span>
                                        <p class="max-md:text-sm text-lg text-bold price-tooltip" title={priceTooltip(post.finalPrice)} data-tooltip={priceTooltip(post.finalPrice)}><img class="ml-4 w-[25px] inline" src={currencyIcon} />{formatPrice(post.finalPrice)}</p>
                                    </div>
                                </div>
                            {/if}
                        {/if}
                    {:else}
                        <div class="aspect-[1/1] md:aspect-[.627] rounded-lg" style="background-size: cover; background-position: top;">
                            <img class="rounded-lg p-2" src={post.tracks? post.tracks[0].albumArt : ""} alt={post.tracks?post.tracks[0].title: ""} />
                            {post.tracks[0].title}
                        </div>
                    {/if}
                {/if}
            {/if}
        {/each}
    </div>
</div>
{#if showInfo}
<div class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50" on:click|self="{() => showInfo = false}">
    <div class="bg-white text-black rounded-xl p-6 max-w-sm w-full mx-4 shadow-xl">
        <div class="flex justify-between items-center mb-4">
            <h2 class="text-lg font-bold">การคำนวณ V-Bucks → บาท</h2>
            <button class="text-gray-500 hover:text-black" on:click="{() => showInfo = false}">✕</button>
        </div>
        <p class="text-sm text-gray-500 mb-3">เว็บไซต์ใช้อัตราแปลงตามแพ็กเกจ V-Bucks ของ Epic Games ดังนี้</p>
        <div class="space-y-2 text-sm">
            <a href="https://store.epicgames.com/p/fortnite--800-v-bucks-core" target="_blank" class="flex justify-between bg-green-50 rounded-lg px-3 py-2 hover:bg-green-100 no-underline">
                <span class="text-green-800">แพ็ก 800 V-Bucks</span>
                <span class="font-bold text-green-900">199 ฿ <span class="font-normal text-xs">(≈ 0.249 ฿/V-Buck)</span></span>
            </a>
            <a href="https://store.epicgames.com/p/fortnite--2400-v-bucks-core" target="_blank" class="flex justify-between bg-blue-50 rounded-lg px-3 py-2 hover:bg-blue-100 no-underline">
                <span class="text-blue-800">แพ็ก 2,400 V-Bucks</span>
                <span class="font-bold text-blue-900">500 ฿ <span class="font-normal text-xs">(≈ 0.208 ฿/V-Buck)</span></span>
            </a>
            <a href="https://store.epicgames.com/p/fortnite--4500-v-bucks-core" target="_blank" class="flex justify-between bg-purple-50 rounded-lg px-3 py-2 hover:bg-purple-100 no-underline">
                <span class="text-purple-800">แพ็ก 4,500 V-Bucks</span>
                <span class="font-bold text-purple-900">799 ฿ <span class="font-normal text-xs">(≈ 0.178 ฿/V-Buck)</span></span>
            </a>
            <a href="https://store.epicgames.com/p/fortnite--12500-v-bucks" target="_blank" class="flex justify-between bg-yellow-50 rounded-lg px-3 py-2 hover:bg-yellow-100 no-underline">
                <span class="text-yellow-800">แพ็ก 12,500 V-Bucks</span>
                <span class="font-bold text-yellow-900">1,999 ฿ <span class="font-normal text-xs">(≈ 0.160 ฿/V-Buck)</span></span>
            </a>
        </div>
        <p class="text-xs text-gray-400 mt-4 leading-relaxed">ระบบเลือกอัตราที่ใกล้เคียงกับจำนวน V-Bucks ของสินค้ามากที่สุด โดยใช้จุดกึ่งกลางระหว่างแต่ละแพ็กเป็นเกณฑ์แบ่ง และปัดราคาขึ้นเสมอ (Math.ceil)</p>
    </div>
</div>
{/if}
{:catch error}
	<p style="color: red">{error.message}</p> <button on:click={load}>โหลดใหม่</button>
{/await}

<!-- <div class="snowflakes" aria-hidden="true">
    <div class="snowflake">
      <div class="inner">❅</div>
    </div>
    <div class="snowflake">
      <div class="inner">❅</div>
    </div>
    <div class="snowflake">
      <div class="inner">❅</div>
    </div>
    <div class="snowflake">
      <div class="inner">❅</div>
    </div>
    <div class="snowflake">
      <div class="inner">❅</div>
    </div>
    <div class="snowflake">
      <div class="inner">❅</div>
    </div>
    <div class="snowflake">
      <div class="inner">❅</div>
    </div>
    <div class="snowflake">
      <div class="inner">❅</div>
    </div>
    <div class="snowflake">
      <div class="inner">❅</div>
    </div>
    <div class="snowflake">
      <div class="inner">❅</div>
    </div>
    <div class="snowflake">
      <div class="inner">❅</div>
    </div>
    <div class="snowflake">
      <div class="inner">❅</div>
    </div>
  </div>

<style>
    /* customizable snowflake styling */
    .snowflake {
      color: #fff;
      font-size: 1em;
      font-family: Arial, sans-serif;
      text-shadow: 0 0 5px #000;
    }
     
    .snowflake,.snowflake .inner{animation-iteration-count:infinite;animation-play-state:running}@keyframes snowflakes-fall{0%{transform:translateY(0)}100%{transform:translateY(110vh)}}@keyframes snowflakes-shake{0%,100%{transform:translateX(0)}50%{transform:translateX(80px)}}.snowflake{position:fixed;top:-10%;z-index:9999;-webkit-user-select:none;user-select:none;cursor:default;animation-name:snowflakes-shake;animation-duration:3s;animation-timing-function:ease-in-out}.snowflake .inner{animation-duration:10s;animation-name:snowflakes-fall;animation-timing-function:linear}.snowflake:nth-of-type(0){left:1%;animation-delay:0s}.snowflake:nth-of-type(0) .inner{animation-delay:0s}.snowflake:first-of-type{left:10%;animation-delay:1s}.snowflake:first-of-type .inner,.snowflake:nth-of-type(8) .inner{animation-delay:1s}.snowflake:nth-of-type(2){left:20%;animation-delay:.5s}.snowflake:nth-of-type(2) .inner,.snowflake:nth-of-type(6) .inner{animation-delay:6s}.snowflake:nth-of-type(3){left:30%;animation-delay:2s}.snowflake:nth-of-type(11) .inner,.snowflake:nth-of-type(3) .inner{animation-delay:4s}.snowflake:nth-of-type(4){left:40%;animation-delay:2s}.snowflake:nth-of-type(10) .inner,.snowflake:nth-of-type(4) .inner{animation-delay:2s}.snowflake:nth-of-type(5){left:50%;animation-delay:3s}.snowflake:nth-of-type(5) .inner{animation-delay:8s}.snowflake:nth-of-type(6){left:60%;animation-delay:2s}.snowflake:nth-of-type(7){left:70%;animation-delay:1s}.snowflake:nth-of-type(7) .inner{animation-delay:2.5s}.snowflake:nth-of-type(8){left:80%;animation-delay:0s}.snowflake:nth-of-type(9){left:90%;animation-delay:1.5s}.snowflake:nth-of-type(9) .inner{animation-delay:3s}.snowflake:nth-of-type(10){left:25%;animation-delay:0s}.snowflake:nth-of-type(11){left:65%;animation-delay:2.5s}
</style> -->
