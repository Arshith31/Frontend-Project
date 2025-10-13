import React, { useEffect, useMemo, useState } from "react";
<div>{e.department} • {e.location}</div>
<div className="mt-1">Joined: {e.joinedAt}</div>
</div>


<div className="mt-3 flex items-center justify-between text-sm">
<div className="text-indigo-600">{e.email}</div>
<div className="text-gray-500">{e.phone}</div>
</div>
</article>
))}
</section>


{/* pagination */}
<nav className="mt-6 flex items-center justify-center gap-2">
<button disabled={page<=1} onClick={()=>setPage(p=>Math.max(1,p-1))} className="px-3 py-1 border rounded disabled:opacity-50">Prev</button>
<div className="px-3 py-1">Page {page} / {totalPages}</div>
<button disabled={page>=totalPages} onClick={()=>setPage(p=>Math.min(totalPages,p+1))} className="px-3 py-1 border rounded disabled:opacity-50">Next</button>
</nav>


{/* modal - employee details */}
{selected && (
<div className="fixed inset-0 bg-black/40 z-40 flex items-center justify-center p-4" onClick={()=>setSelected(null)}>
<div className="bg-white rounded-lg shadow-lg max-w-xl w-full p-6" onClick={(e)=>e.stopPropagation()}>
<div className="flex items-start gap-4">
<div className="h-20 w-20 rounded-full flex items-center justify-center text-white text-xl font-bold" style={{background:`hsl(${selected.avatarColorSeed} 70% 40%)`}}>
{initials(selected.name)}
</div>
<div className="flex-1">
<h2 className="text-lg font-semibold">{selected.name}</h2>
<div className="text-sm text-gray-600">{selected.title} — {selected.department}</div>
<div className="text-sm text-gray-500 mt-1">{selected.location} • Joined {selected.joinedAt}</div>
</div>
</div>


<div className="mt-4 text-sm text-gray-700">{selected.bio}</div>


<div className="mt-4 grid grid-cols-1 sm:grid-cols-2 gap-2 text-sm text-gray-700">
<div><strong>Email:</strong> {selected.email}</div>
<div><strong>Phone:</strong> {selected.phone}</div>
</div>


<div className="mt-6 flex justify-end gap-2">
<button onClick={()=>{ navigator.clipboard?.writeText(selected.email); }} className="px-3 py-2 border rounded">Copy Email</button>
<button onClick={()=>setSelected(null)} className="px-3 py-2 bg-indigo-600 text-white rounded">Close</button>
</div>
</div>
</div>
)}


{/* small footer with quick tips */}
<footer className="mt-8 text-xs text-gray-500 text-center">Tip: Click any card to view more details. Replace mock data with API calls for real data.</footer>
</div>
);
}
