export async function onRequest(context) {
    const { request, env, next } = context;
    const url = new URL(request.url);
    const path = url.pathname.replace(/^\/+|\/+$/g, "");
    const KV = env.SHORTLINKS; // Nama binding KV di Cloudflare Pages

    // 1. ENDPOINT API UNTUK DASHBOARD (POST /api/links)
    if (url.pathname === "/api/links") {
        // Cek autentikasi password
        const authHeader = request.headers.get("Authorization");
        if (authHeader !== "Bearer kevin134") {
            return new Response(JSON.stringify({ error: "Unauthorized" }), {
                status: 401,
                headers: { "Content-Type": "application/json" }
            });
        }

        if (!KV) {
            return new Response(JSON.stringify({ error: "KV Binding 'SHORTLINKS' belum diatur di Cloudflare Pages!" }), {
                status: 500,
                headers: { "Content-Type": "application/json" }
            });
        }

        // GET: Ambil semua daftar link & statistik
        if (request.method === "GET") {
            const list = await KV.list();
            const items = [];
            for (const key of list.keys) {
                const raw = await KV.get(key.name);
                if (raw) {
                    try {
                        items.push(JSON.parse(raw));
                    } catch (e) {}
                }
            }
            // Urutkan dari yang terbaru dibuat
            items.sort((a, b) => (b.timestamp || 0) - (a.timestamp || 0));
            return new Response(JSON.stringify(items), {
                headers: { "Content-Type": "application/json" }
            });
        }

        // POST: Simpan link baru (Single atau Bulk)
        if (request.method === "POST") {
            const body = await request.json();
            const entries = Array.isArray(body) ? body : [body];
            const created = [];

            for (const item of entries) {
                if (!item.slug || !item.url) continue;
                const existing = await KV.get(item.slug);
                if (existing && !item.overwrite) {
                    continue; // Lewati jika kode sudah ada
                }
                const record = {
                    slug: item.slug,
                    url: item.url,
                    clicks: 0,
                    createdAt: new Date().toLocaleDateString("id-ID", {
                        day: "2-digit",
                        month: "short",
                        year: "numeric"
                    }),
                    timestamp: Date.now()
                };
                await KV.put(item.slug, JSON.stringify(record));
                created.push(record);
            }

            return new Response(JSON.stringify({ success: true, created }), {
                headers: { "Content-Type": "application/json" }
            });
        }

        // DELETE: Hapus link
        if (request.method === "DELETE") {
            const slug = url.searchParams.get("slug");
            if (slug) {
                await KV.delete(slug);
            }
            return new Response(JSON.stringify({ success: true }), {
                headers: { "Content-Type": "application/json" }
            });
        }
    }

    // 2. HALAMAN UTAMA (Dashboard)
    if (!path || path === "index.html") {
        return next();
    }

    // 3. REDIRECT PENGUNJUNG KE URL ASLI (/kodeacak.mp4)
    if (KV) {
        const slug = decodeURIComponent(path);
        const normalizedSlug = slug.endsWith(".mp4") ? slug : `${slug}.mp4`;
        const rawData = await KV.get(normalizedSlug);

        if (rawData) {
            try {
                const record = JSON.parse(rawData);
                // Tambah jumlah klik di background tanpa memperlambat redirect
                record.clicks = (record.clicks || 0) + 1;
                context.waitUntil(KV.put(normalizedSlug, JSON.stringify(record)));

                // Redirect langsung (302) ke URL iklan/Shopee asli
                return Response.redirect(record.url, 302);
            } catch (e) {
                // Fallback jika format lama
                return Response.redirect(rawData, 302);
            }
        }
    }

    // Jika slug tidak ditemukan, lanjutkan ke halaman statis / 404
    return next();
}
