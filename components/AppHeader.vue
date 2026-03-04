<template>
    <header class="bg-black relative">
        <div class="flex flex-row">
            <div class="brand-logo w-[20%] lg:pl-[120px] pl-2 md:pl-[20px] rounded-tr-[52px] absolute h-full bg-black">
                <div class="lg:text-5xl text-lg text-medium text-white uppercase block h-full flex items-center justify-center">
                    Logo
                </div>
            </div>
             <nav class="flex flex-col w-full">
                <div class="flex w-full bg-gradient-to-r from-[#F8E889] to-[#E4B764] items-center">
                    <ul :class="[
                        'px-4 py-2 lg:flex items-center transition-all duration-300 ease-in-out justify-between lg:w-full w-[250px] bg-black lg:bg-transparent h-[100vh] lg:h-auto -right-[300px] top-[48px] lg:top-0 z-10 lg:ml-[20%] absolute lg:relative ml-0',
                        display ? '' : 'right-0'
                    ]">
                        <li class="relative z-10 group">
                            <a href="#" class="text-sm uppercase px-3 py-2 inline-block w-full text-white lg:text-black rounded-2xl hover:text-white hover:bg-linear-to-t hover:from-[#000000] hover:from-30% hover:to-[#5C5C5C]">lịch trực tiếp</a>
                            <ul class="pt-[35px] absolute -top-[3px] -z-1 duration-300 ease-out hidden group-hover:block w-full backdrop-blur-md bg-white/30 px-1 pb-2 rounded-2xl">
                                <li>
                                    <a href="#" class="px-2 py-2 flex items-center uppercase rounded-2xl w-full hover:backdrop-blur-md hover:bg-white/20 text-sm">
                                        <img src="~/assets/b1.gif" width="20" height="20" alt="">
                                       <span class="ml-1">BÓNG ĐÁ</span>
                                    </a>
                                </li>
                                <li>
                                    <a href="#" class="px-3 py-2 uppercase rounded-2xl flex items-center w-full hover:backdrop-blur-md hover:bg-white/20 text-sm">
                                        <img src="~/assets/d1.gif" width="20" height="20" alt="">
                                        <span class="ml-1"> Đua bi</span>
                                    </a>
                                </li>
                            </ul>
                        </li>
                       <li>
                            <a href="#" class="text-sm uppercase px-3 py-2 rounded-2xl inline-block w-full text-white lg:text-black hover:text-white hover:bg-linear-to-t hover:from-[#000000] hover:from-30% hover:to-[#5C5C5C]">lịch thi đấu</a>
                        </li>
                        <li>
                            <a href="#" class="text-sm uppercase px-3 py-2 rounded-2xl text-white lg:text-black inline-block w-full hover:text-white hover:bg-linear-to-t hover:from-[#000000] hover:from-30% hover:to-[#5C5C5C]">tỷ lệ kèo</a>
                        </li>
                        <li>
                            <a href="#" class="text-sm uppercase px-3 py-2 rounded-2xl hover:text-white text-white lg:text-black inline-block w-full hover:bg-linear-to-t hover:from-[#000000] hover:from-30% hover:to-[#5C5C5C]">kết quả</a>
                        </li>
                        <li>
                            <a href="#" class="text-sm uppercase px-3 py-2 rounded-2xl hover:text-white text-white lg:text-black inline-block w-full hover:bg-linear-to-t hover:from-[#000000] hover:from-30% hover:to-[#5C5C5C]">phòng chat</a>
                        </li>
                        <li>
                            <a href="#" class="text-sm uppercase px-3 py-2 rounded-2xl hover:text-white text-white lg:text-black inline-block w-full hover:bg-linear-to-t hover:from-[#000000] hover:from-30% hover:to-[#5C5C5C]">tin tức</a>
                        </li>
                    </ul>
                    <div class="lg:pr-[120px] pr-2 md:pr-[20px] ml-auto lg:ml-0 relative pt-2 pb-2 flex items-center gap-2">
                        <div class="flex flex-row items-center gap-2 ml-auto p-[3px] rounded-full leading-none bg-linear-to-t text-sm from-[#000000] from-30% to-[#5C5C5C]">
                            <div class="bg-white rounded-full p-[2px] flex w-full items-center">
                                <img src="~/assets/golden.png" width="18" height="18" alt="">
                                <span class="w-full px-1 text-sm">1000</span>
                                <button class="bg-linear-to-t text-sm from-[#E4B764] from-30% to-[#F8E889] w-[36px] h-[18px] rounded-full flex items-center justify-center">
                                   <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" width="16" height="16" fill="currentColor"><path d="M11 11V5H13V11H19V13H13V19H11V13H5V11H11Z"></path></svg>
                                </button>
                            </div>
                            <div class="flex items-center relative">
                                 <div class="flex items-center gap-1 mr-8">
                                    <span>
                                        <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24"><path fill="url(#gradient-9t8vlbx)" d="M19 12.59V10c0-3.22-2.18-5.93-5.14-6.74C13.57 2.52 12.85 2 12 2s-1.56.52-1.86 1.26C7.18 4.08 5 6.79 5 10v2.59L3.29 14.3a1 1 0 0 0-.29.71v2c0 .55.45 1 1 1h16c.55 0 1-.45 1-1v-2c0-.27-.11-.52-.29-.71zM14.82 20H9.18c.41 1.17 1.51 2 2.82 2s2.41-.83 2.82-2"/><defs><linearGradient id="gradient-9t8vlbx" x1="50%" y1="100%" x2="50%" y2="0%"><stop offset="0%" stop-color="#e4b764"/><stop offset="100%" stop-color="#f8e889"/></linearGradient></defs></svg>
                                    </span>
                                    <span>
                                        <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 48 48"><path fill="url(#gradient-9iu137p)" d="M4.02 13.747A6.25 6.25 0 0 1 10.25 8h27.5a6.25 6.25 0 0 1 6.236 5.828L24.002 24.35zM4 16.567V33.75A6.25 6.25 0 0 0 10.25 40h27.5A6.25 6.25 0 0 0 44 33.75V16.646L24.582 26.87a1.25 1.25 0 0 1-1.168-.002z"/><defs><linearGradient id="gradient-9iu137p" x1="50%" y1="100%" x2="50%" y2="0%"><stop offset="0%" stop-color="#e4b764"/><stop offset="100%" stop-color="#f8e889"/></linearGradient></defs></svg>
                                    </span>
                                    <span>
                                        <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 512 512"><path fill="url(#gradient-oeig3fo)" d="M32 456a24 24 0 0 0 24 24h400a24 24 0 0 0 24-24V176H32Zm320-244a4 4 0 0 1 4-4h40a4 4 0 0 1 4 4v40a4 4 0 0 1-4 4h-40a4 4 0 0 1-4-4Zm0 80a4 4 0 0 1 4-4h40a4 4 0 0 1 4 4v40a4 4 0 0 1-4 4h-40a4 4 0 0 1-4-4Zm-80-80a4 4 0 0 1 4-4h40a4 4 0 0 1 4 4v40a4 4 0 0 1-4 4h-40a4 4 0 0 1-4-4Zm0 80a4 4 0 0 1 4-4h40a4 4 0 0 1 4 4v40a4 4 0 0 1-4 4h-40a4 4 0 0 1-4-4Zm0 80a4 4 0 0 1 4-4h40a4 4 0 0 1 4 4v40a4 4 0 0 1-4 4h-40a4 4 0 0 1-4-4Zm-80-80a4 4 0 0 1 4-4h40a4 4 0 0 1 4 4v40a4 4 0 0 1-4 4h-40a4 4 0 0 1-4-4Zm0 80a4 4 0 0 1 4-4h40a4 4 0 0 1 4 4v40a4 4 0 0 1-4 4h-40a4 4 0 0 1-4-4Zm-80-80a4 4 0 0 1 4-4h40a4 4 0 0 1 4 4v40a4 4 0 0 1-4 4h-40a4 4 0 0 1-4-4Zm0 80a4 4 0 0 1 4-4h40a4 4 0 0 1 4 4v40a4 4 0 0 1-4 4h-40a4 4 0 0 1-4-4ZM456 64h-55.92V32h-48v32H159.92V32h-48v32H56a23.8 23.8 0 0 0-24 23.77V144h448V87.77A23.8 23.8 0 0 0 456 64"/><defs><linearGradient id="gradient-oeig3fo" x1="50%" y1="100%" x2="50%" y2="0%"><stop offset="0%" stop-color="#e4b764"/><stop offset="100%" stop-color="#f8e889"/></linearGradient></defs></svg>
                                    </span>
                                 </div>
                                <div class="absolute -right-1">
                                    <div class="w-[32px] h-[32px] bg-[url('~/assets/frame.png')] bg-cover bg-center relative flex items-center justify-center">
                                        <div class="rounded-full overflow-hidden w-[20px] h-[20px]">
                                            <img src="~/assets/avatar.jpg" width="26" height="26" alt="">
                                        </div>
                                        <div class="absolute w-[20px] h-[20px] top-4 right-0 flex items-center justify-center">
                                            <svg xmlns="http://www.w3.org/2000/svg" class="w-full" viewBox="0 0 24 24"><path fill="url(#gradient-ueomnnb)" d="M12 1.75a2.63 2.63 0 0 0-1.32.355l-6.61 3.8l-.002.002A2.65 2.65 0 0 0 2.75 8.198v7.603a2.64 2.64 0 0 0 1.318 2.292l.003.002l6.608 3.799h.002a2.63 2.63 0 0 0 2.639 0h.001l6.608-3.8h.003A2.65 2.65 0 0 0 21.25 15.8V8.2a2.65 2.65 0 0 0-1.318-2.292l-6.61-3.8l-.002-.002A2.63 2.63 0 0 0 12 1.75"/><defs><linearGradient id="gradient-ueomnnb" x1="15%" y1="85%" x2="85%" y2="15%"><stop offset="0%" stop-color="#f8e889"/><stop offset="50%" stop-color="#e4b764"/><stop offset="100%" stop-color="#eeba3c"/></linearGradient></defs></svg>
                                            <span class="z-[2] absolute block w-[15px] h-[15px] text-[8px] bg-linear-to-t from-[#000000] from-30% to-[#5C5C5C] rounded-full text-yellow-500 flex items-center justify-center">20</span>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>
                        <div @click="onDisplay" class="flex justify-center items-center p-1 rounded-full bg-black w-8 h-8 lg:hidden cursor-pointer">
                            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24"><path fill="url(#gradient-7zyzd5b)" fill-rule="evenodd" d="M3 16h18v2H3zm0-5h18v2H3zm0-5h18v2H3z"/><defs><linearGradient id="gradient-7zyzd5b" x1="15%" y1="85%" x2="85%" y2="15%"><stop offset="NaN%" stop-color="#f8e889"/></linearGradient></defs></svg>
                        </div>
                    </div>
                </div>
                <div class="flex relative items-center">

                    <div class="ml-20 lg:ml-[20%] lg:hidden block">
                         <button @click="onShow" class="bg-linear-to-t text-sm from-[#E4B764] from-30% to-[#F8E889] w-[21px] h-[21px] rounded-full flex items-center justify-center">
                            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" width="16" height="16" fill="currentColor"><path d="M11 11V5H13V11H19V13H13V19H11V13H5V11H11Z"></path></svg>
                        </button>
                    </div>
                    <ul 
                        :class="[
                            'p-2 lg:flex lg:ml-[20%] lg:w-full w-[250px] left-3 transition-all duration-300 ease-in-out lg:left-0 top-[47px] lg:top-0 bg-black items-center justify-between absolute lg:relative m-0',
                            !showed ? 'hidden' : ''
                            ]">
                        <li>
                            <a href="#" class="flex items-center px-3 py-2 lg:p-0 bg-linear-to-t text-sm from-[#E4B764] from-30% to-[#F8E889] text-transparent bg-clip-text">
                                <span class="w-[18px] h-[18px]">
                                    <svg xmlns="http://www.w3.org/2000/svg" class="w-full" viewBox="0 0 16 16">
                                        <path fill="url(#gradient-91xuc43)" d="M16 2a2 2 0 0 0-2-2H2a2 2 0 0 0-2 2v8a2 2 0 0 0 2 2h9.586a1 1 0 0 1 .707.293l2.853 2.853a.5.5 0 0 0 .854-.353zM3.5 3h9a.5.5 0 0 1 0 1h-9a.5.5 0 0 1 0-1m0 2.5h9a.5.5 0 0 1 0 1h-9a.5.5 0 0 1 0-1m0 2.5h5a.5.5 0 0 1 0 1h-5a.5.5 0 0 1 0-1"/>
                                        <defs>
                                            <linearGradient id="gradient-91xuc43" x1="50%" y1="100%" x2="50%" y2="0%">
                                                <stop offset="0%" stop-color="#e4b764"/>
                                                <stop offset="100%" stop-color="#f8e889"/>
                                            </linearGradient>
                                        </defs>
                                    </svg>
                                </span>
                               <span>Bảng Tin</span>
                            </a>
                        </li>
                        <li>
                            <a href="#" class="flex items-center px-3 py-2 lg:p-0 bg-linear-to-t text-sm from-[#E4B764] from-30% to-[#F8E889] text-transparent bg-clip-text">
                                <span class="w-[18px] h-[18px]">
                                    <svg xmlns="http://www.w3.org/2000/svg" class="w-full" viewBox="0 0 24 24">
                                        <path fill="url(#gradient-facjcp7)" d="M16.275 10.51q.292-.187.292-.51t-.292-.51l-3.836-2.47q-.298-.212-.619-.038t-.32.547v4.942q0 .373.32.547t.618-.037zM8.115 17q-.69 0-1.152-.462T6.5 15.385V4.615q0-.69.463-1.153T8.116 3h10.769q.69 0 1.153.462t.462 1.153v10.77q0 .69-.462 1.152T18.884 17zm-3 3q-.69 0-1.152-.462T3.5 18.385V7.115q0-.213.143-.356T4 6.616t.357.143t.143.357v11.269q0 .23.192.423t.423.192h11.27q.213 0 .356.143t.144.357t-.144.357t-.356.143z"/>
                                        <defs>
                                            <linearGradient id="gradient-facjcp7" x1="50%" y1="100%" x2="50%" y2="0%">
                                                <stop offset="0%" stop-color="#e4b764"/><stop offset="100%" stop-color="#f8e889"/>
                                            </linearGradient>
                                        </defs>
                                    </svg>
                                </span>
                                <span>Reels</span>
                            </a>
                        </li>
                        <li>
                            <a href="#" class="flex items-center px-3 py-2 lg:p-0 bg-linear-to-t text-sm from-[#E4B764] from-30% to-[#F8E889] text-transparent bg-clip-text">
                                <span class="w-[18px] h-[18px]">
                                <svg xmlns="http://www.w3.org/2000/svg" class="w-full" viewBox="0 0 256 256">
                                        <path fill="url(#gradient-p5m9alw)" d="M232 208a8 8 0 0 1-8 8H32a8 8 0 0 1 0-16h192a8 8 0 0 1 8 8m0-152v112a16 16 0 0 1-16 16H40a16 16 0 0 1-16-16V56a16 16 0 0 1 16-16h176a16 16 0 0 1 16 16m-68 56a8 8 0 0 0-3.41-6.55l-40-28A8 8 0 0 0 108 84v56a8 8 0 0 0 12.59 6.55l40-28A8 8 0 0 0 164 112"/>
                                        <defs>
                                            <linearGradient id="gradient-p5m9alw" x1="50%" y1="100%" x2="50%" y2="0%">
                                                <stop offset="0%" stop-color="#e4b764"/>
                                                <stop offset="100%" stop-color="#f8e889"/>
                                            </linearGradient>
                                        </defs>
                                    </svg>
                                </span>
                                <span>Highlight</span>
                            </a>
                        </li>
                        <li class="flex items-center">
                            <a href="#" class="flex items-center px-3 py-2 lg:p-0 bg-linear-to-t text-sm from-[#E4B764] from-30% to-[#F8E889] text-transparent bg-clip-text">
                                 <span class="w-[18px] h-[18px]">
                                    <svg id="Star-Messages--Streamline-Atlas" class="w-full" xmlns="http://www.w3.org/2000/svg" viewBox="-0.5 -0.5 16 16">
                                        <defs>
                                            <linearGradient id="gradient-knagji0" x1="50%" y1="100%" x2="50%" y2="0%">
                                                <stop offset="0%" stop-color="#e4b764"/>
                                                <stop offset="100%" stop-color="#f8e889"/>
                                            </linearGradient>
                                        </defs>
                                        <path d="m9.2875 5.456250000000001 0.55625 1.18125 1.2375 0.1875 -0.8937499999999999 0.91875 0.20625000000000002 1.29375 -1.10625 -0.6125 -1.10625 0.6125 0.21250000000000002 -1.29375L7.5 6.825l1.2375 -0.1875 0.55 -1.18125z" fill="url(#gradient-knagji0)" stroke-width="1"/><path d="M14.0625 6.28125v6.5625l-1.7874999999999999 -1.7937500000000002h-5.36875a2.38125 2.38125 0 0 1 -2.3125 -1.7874999999999999 2.35625 2.35625 0 0 1 -0.075 -0.625v-2.35625a2.3874999999999997 2.3874999999999997 0 0 1 2.3874999999999997 -2.3874999999999997h4.76875a2.3874999999999997 2.3874999999999997 0 0 1 2.3874999999999997 2.3874999999999997Z" fill="none" stroke="url(#gradient-knagji0)" stroke-miterlimit="10" stroke-width="1"/><path d="M10.48125 3.2937499999999997v0.625h-3.5749999999999997a2.3874999999999997 2.3874999999999997 0 0 0 -2.3874999999999997 2.3874999999999997v1.7874999999999999H2.725L0.9375 9.85625V3.2937499999999997a2.3874999999999997 2.3874999999999997 0 0 1 2.3874999999999997 -2.3874999999999997H8.125a2.3874999999999997 2.3874999999999997 0 0 1 2.35625 2.3874999999999997Z" fill="none" stroke="url(#gradient-knagji0)" stroke-miterlimit="10" stroke-width="1"/>
                                    </svg>
                                </span>
                                <span>Tip Kèo</span>
                            </a>
                        </li>
                        <li class="flex items-center">
                            <a href="#" class="flex items-center px-3 py-2 lg:p-0 bg-linear-to-t text-sm from-[#E4B764] from-30% to-[#F8E889] text-transparent bg-clip-text">
                                <span class="w-[18px] h-[18px]">
                                    <svg xmlns="http://www.w3.org/2000/svg" class="w-full" viewBox="0 0 512 512">
                                        <path fill="url(#gradient-x5z1gfj)" fill-rule="evenodd" d="M469.334 106.667v298.667H42.667V106.667zM128 341.334l-42.667-.001v21.334H128zm213.333-192.001H170.667v213.334h170.666zm85.334 192H384v21.334h42.667zM213.334 202.667l96 53.333l-96 53.334zm213.333 74.666H384v21.334h42.667zm-298.667 0H85.333v21.334H128zm298.667-64H384v21.334h42.667zm-298.667 0H85.333v21.334H128zm298.667-64H384v21.334h42.667zm-298.667 0H85.334l-.001 21.334H128z"/>
                                        <defs>
                                            <linearGradient id="gradient-x5z1gfj" x1="50%" y1="100%" x2="50%" y2="0%">
                                                <stop offset="0%" stop-color="#e4b764"/><stop offset="100%" stop-color="#f8e889"/>
                                            </linearGradient>
                                        </defs>
                                    </svg>
                                </span>
                                <span>Phim Ảnh</span>
                            </a>
                        </li>
                        <li class="flex items-center">
                            <a href="#" class="flex items-center px-3 py-2 lg:p-0 bg-linear-to-t text-sm from-[#E4B764] from-30% to-[#F8E889] text-transparent bg-clip-text">
                                <span class="w-[18px] h-[18px]">
                                <svg xmlns="http://www.w3.org/2000/svg" class="w-full" viewBox="0 0 24 24">
                                    <path fill="url(#gradient-pheyydq)" d="M14 9.9V8.2q.825-.35 1.688-.525T17.5 7.5q.65 0 1.275.1T20 7.85v1.6q-.6-.225-1.213-.337T17.5 9q-.95 0-1.825.238T14 9.9m0 5.5v-1.7q.825-.35 1.688-.525T17.5 13q.65 0 1.275.1t1.225.25v1.6q-.6-.225-1.213-.338T17.5 14.5q-.95 0-1.825.225T14 15.4m0-2.75v-1.7q.825-.35 1.688-.525t1.812-.175q.65 0 1.275.1T20 10.6v1.6q-.6-.225-1.213-.338T17.5 11.75q-.95 0-1.825.238T14 12.65m-1 4.4q1.1-.525 2.213-.788T17.5 16q.9 0 1.763.15T21 16.6V6.7q-.825-.35-1.713-.525T17.5 6q-1.175 0-2.325.3T13 7.2zM12 20q-1.2-.95-2.6-1.475T6.5 18q-1.05 0-2.062.275T2.5 19.05q-.525.275-1.012-.025T1 18.15V6.1q0-.275.138-.525T1.55 5.2q1.175-.575 2.413-.888T6.5 4q1.45 0 2.838.375T12 5.5q1.275-.75 2.663-1.125T17.5 4q1.3 0 2.538.313t2.412.887q.275.125.413.375T23 6.1v12.05q0 .575-.487.875t-1.013.025q-.925-.5-1.937-.775T17.5 18q-1.5 0-2.9.525T12 20"/>
                                    <defs>
                                        <linearGradient id="gradient-pheyydq" x1="50%" y1="100%" x2="50%" y2="0%">
                                            <stop offset="0%" stop-color="#e4b764"/>
                                            <stop offset="100%" stop-color="#f8e889"/>
                                        </linearGradient>
                                    </defs>
                                </svg>
                            </span>
                                <span>Truyện Tranh</span>
                            </a>
                        </li>
                    </ul>
                    <div class="lg:pr-[120px] pr-2 md:pr-[20px] ml-auto lg:ml-0 flex flex-row items-center py-2 gap-3">
                        <div class="flex flex-row items-center p-[4px] w-[140px] rounded-full bg-white space-x-2">
                            <span><img src="~/assets/vietnam.png" width="21" alt=""></span>
                            <div class="mr-3 text-sm uppercase">tiếng việt</div>
                        </div>
                        <button
                            @click="toggle"
                            :class="[
                            'relative w-12 h-6 flex border-yellow-500 border-1 items-center rounded-full p-1 transition-colors duration-300 bg-linear-to-t from-[#000000] from-30% to-[#5C5C5C]',
                            ]"
                        >
                            <span
                            :class="[
                                'w-6 h-6 bg-black rounded-full border-1 border-yellow-500 shadow-md transform transition-transform duration-300 flex items-center justify-center',
                                enabled ? 'translate-x-6' : '-translate-x-2'
                            ]"
                            >
        
                             <svg v-if="!enabled" xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24">
                                <g fill="none"><path d="m12.593 23.258l-.011.002l-.071.035l-.02.004l-.014-.004l-.071-.035q-.016-.005-.024.005l-.004.01l-.017.428l.005.02l.01.013l.104.074l.015.004l.012-.004l.104-.074l.012-.016l.004-.017l-.017-.427q-.004-.016-.017-.018m.265-.113l-.013.002l-.185.093l-.01.01l-.003.011l.018.43l.005.012l.008.007l.201.093q.019.005.029-.008l.004-.014l-.034-.614q-.005-.018-.02-.022m-.715.002a.02.02 0 0 0-.027.006l-.006.014l-.034.614q.001.018.017.024l.015-.002l.201-.093l.01-.008l.004-.011l.017-.43l-.003-.012l-.01-.01z" fill="url(#gradient-657or92)"/>
                                    <path fill="url(#gradient-657or92)" d="M12 19a1 1 0 0 1 1 1v1a1 1 0 1 1-2 0v-1a1 1 0 0 1 1-1m6.364-2.05l.707.707a1 1 0 0 1-1.414 1.414l-.707-.707a1 1 0 0 1 1.414-1.414m-12.728 0a1 1 0 0 1 1.497 1.32l-.083.094l-.707.707a1 1 0 0 1-1.497-1.32l.083-.094zM12 6a6 6 0 1 1 0 12a6 6 0 0 1 0-12m-8 5a1 1 0 0 1 .117 1.993L4 13H3a1 1 0 0 1-.117-1.993L3 11zm17 0a1 1 0 1 1 0 2h-1a1 1 0 1 1 0-2zM4.929 4.929a1 1 0 0 1 1.32-.083l.094.083l.707.707a1 1 0 0 1-1.32 1.497l-.094-.083l-.707-.707a1 1 0 0 1 0-1.414m14.142 0a1 1 0 0 1 0 1.414l-.707.707a1 1 0 1 1-1.414-1.414l.707-.707a1 1 0 0 1 1.414 0M12 2a1 1 0 0 1 1 1v1a1 1 0 1 1-2 0V3a1 1 0 0 1 1-1"/></g>
                                    <defs>
                                    <linearGradient id="gradient-657or92" x1="15%" y1="85%" x2="85%" y2="15%">
                                        <stop offset="NaN%" stop-color="#f8e889"/>
                                    </linearGradient>
                                </defs>
                            </svg>
                             <svg v-else xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24">
                                <path fill="url(#gradient-95bgto6)" d="M12 11.807A9 9 0 0 1 10.049 2a9.94 9.94 0 0 0-5.12 2.735c-3.905 3.905-3.905 10.237 0 14.142c3.906 3.906 10.237 3.905 14.143 0a9.95 9.95 0 0 0 2.735-5.119A9 9 0 0 1 12 11.807"/>
                                <defs>
                                    <linearGradient id="gradient-95bgto6" x1="15%" y1="85%" x2="85%" y2="15%">
                                        <stop offset="NaN%" stop-color="#f8e889"/>
                                    </linearGradient>
                                </defs>
                            </svg>
                            </span>
                        </button>
                    </div>
                </div>
            </nav>
        </div>
    </header>
</template>
<script setup lang="ts">
    import { ref } from "vue"
    const enabled = ref<boolean>(false)
    const showed = ref<boolean>(false)
    const display = ref<boolean>(false)

    const onShow = () => {
        showed.value = !showed.value
    }
    const toggle = (): void => {
    enabled.value = !enabled.value
    }
    const onDisplay = () => {
        display.value = !display.value
    }
</script>